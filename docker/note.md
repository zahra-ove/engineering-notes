1. docker run -it ubuntu
`-it` => interactive mode
it means, we get access to terminal of this container by using `it` flag

2. to count approximately number of installed packages in ubuntu system:

`dpkg -l | wc -l`

---
3. 
# Docker Graceful Shutdown

## How `docker stop` Works

The `docker stop` command initiates a graceful shutdown by following these steps:

1. **Send `SIGTERM`:** Docker asks the main process to terminate.
2. **Graceful Shutdown:** The application can finish ongoing requests, close database connections, and release resources if it handles the signal correctly.
3. **Wait for Timeout:** Docker waits for a grace period (10 seconds by default on Linux).
4. **Send `SIGKILL`:** If the process has not exited, Docker forcibly terminates it.

## Difference Between `docker stop` and `docker kill`

| Command | Behavior |
|---|---|
| `docker stop <container>` | Sends `SIGTERM`, waits, then sends `SIGKILL` if necessary. |
| `docker kill <container>` | Sends `SIGKILL` by default, terminating the process immediately. |
| `docker stop -t 30 <container>` | Waits up to 30 seconds before forcefully terminating the process. |

## Key Takeaway

`docker stop` **allows graceful shutdown but does not guarantee it**. The application must handle termination signals correctly and complete its cleanup before the timeout expires.

---

`docker ps -l` displays the latest created container, regardless of its current state.

- docker: Docker CLI.
- ps: Lists containers.
- -l: Short for --latest; shows the most recently created container.

---

`docker ps -q` displays only the container IDs of running containers, without additional details.

---

# Docker: `stop` vs `kill`

### `docker stop`
- Sends `SIGTERM` to the container's main process.
- Allows the application to shut down gracefully and clean up resources.
- If the process does not exit within the timeout, Docker sends `SIGKILL`.
- Default timeout on Linux: **10 seconds**.

```bash
docker stop <container>
```

### `docker kill`
- Sends `SIGKILL` by default.
- Terminates the process immediately without allowing graceful cleanup.
- Can send a different signal using the `--signal` option.

```bash
docker kill <container>
```

### Key Differences

| Feature | `docker stop` | `docker kill` |
|---|---|---|
| Default signal | `SIGTERM` | `SIGKILL` |
| Graceful shutdown | Yes, if supported by the application | No, by default |
| Waits for timeout | Yes | No |
| Typical use | Normal shutdown | Immediate termination |

**Key takeaway:** Use `docker stop` for normal shutdowns and `docker kill` when immediate termination is required.

---

`docker kill $(docker ps -q)`
kills all running containers immediately

---

## `docker diff`: See What Changed in the R/W Layer

Syntax: `docker diff <container-name-or-id>`
(newer form: `docker container diff <container>`, which does the same thing)

**What it does:** Lists every file and directory that was added, changed, or deleted
in a container's filesystem compared to its image.
In other words, it shows **the contents of the container's R/W layer**.

| Symbol | Meaning                          |
|--------|----------------------------------|
| `A`    | **Added**: file/dir was created  |
| `C`    | **Changed**: file/dir was modified |
| `D`    | **Deleted**: file/dir was removed |

### Example
    docker run -it --name test ubuntu bash
    # inside the container:
    echo hi > /root/note.txt
    rm /etc/legal
    exit

    docker diff test

Output:
    C /root
    A /root/note.txt
    C /etc
    D /etc/legal

### Notes
- A parent directory shows as `C` when something inside it is added or deleted
  (e.g., `C /root` because `note.txt` was added).
- It also works on **stopped** containers. The R/W layer exists until `docker rm`.
- Files written to **volumes** are NOT shown. Volumes are not part of the R/W layer.
- The image itself is never changed. `docker diff` proves that all changes live
  only in the container layer.

### Use cases
- **Debugging:** find out where an app writes files at runtime (logs, cache, temp files).
- **Disk usage:** find out why a container keeps growing in size.
- **Before `docker commit`:** check exactly what will be saved into a new image.
- **Security/auditing:** detect unexpected file changes inside a container.

---

## Docker: Image Layers vs. Container R/W Layer

- An **image** is a stack of **read-only (R/O) layers**. Each Dockerfile
  instruction (FROM, RUN, COPY, ...) creates one layer. Once built, layers never change.
- When you `docker run` an image, Docker adds a **thin read-write (R/W) layer**
  on top. This is the **container layer**. It starts empty.
- **All changes made inside a container go only into this top R/W layer.**

### How file operations work
| Operation        | What happens                                                        |
|------------------|---------------------------------------------------------------------|
| Read a file      | Docker searches layers top → bottom and returns the first match.    |
| Create a file    | Written only to the R/W layer.                                      |
| Modify a file    | **Copy-on-Write (CoW):** the file is copied up from the image layer |
|                  | into the R/W layer, then the copy is modified. Original untouched.  |
| Delete a file    | A "whiteout" marker is added in the R/W layer to hide it.           |
|                  | The file still exists in the image layer.                           |

### Why it matters
1. **Sharing:** Many containers can share the same image layers on disk.
   Each container only adds its own small R/W layer.
2. **Immutability:** Containers cannot change or corrupt the image.
3. **Ephemeral data:** `docker rm` deletes the R/W layer and everything written to it.
   → Use **volumes** for data that must persist (e.g., databases).

### Analogy
Image = a printed book (read-only).
R/W layer = a transparent sheet on top. You write on the sheet, the book stays unchanged.

---

**Docker: Image & Container Layers**

- **Image = read-only layers.** These are shared by all containers created from the same image and stored on disk only once.
- **Each container gets its own thin R/W layer** (the container layer) on top of the image layers.
- **All writes go to the container layer only.** The image and other containers are not affected.
- **Copy-on-Write (CoW):**
  - Modify an image file → it's first copied up into the container layer, then changed.
  - Delete a file → a "whiteout" marker is added; the original stays in the image.
  - Handled by the storage driver (usually `overlay2`).
- **The container layer is ephemeral:**
  - `docker stop` / `start` → data kept.
  - `docker rm` → container layer and its data are deleted.
- **For persistent or shared data → use Volumes / Bind mounts** (`-v name:/path`).
  - Data survives container removal.
  - Can be shared between containers.
  - Faster for heavy writes (DBs, logs).
- **Useful commands:**
  - `docker diff <container>` → changes in the R/W layer (A = added, C = changed, D = deleted)
  - `docker ps -s` → size of the R/W layer (`virtual` = image + R/W layer)

```
[Container A R/W]   [Container B R/W]
         \               /
     [Image Layers – Read-only, Shared]
```


---

# `docker diff` & `docker commit`

## Background: Container Filesystem (overlay2)
- **lowerdir**: the image layers. Read-only and shared between containers.
- **upperdir**: the container's own writable layer, at `/var/lib/docker/overlay2/<id>/diff`.
- **merged**: the combined view the container sees as `/`.
- **Copy-up**: when a file from the image is modified, it is first copied to upperdir, then changed there.
- **Whiteout**: when a file from the image is deleted, a char device `0/0` is created in upperdir to hide it.
- **Opaque dir**: a directory marked with xattr `trusted.overlay.opaque=y`, which hides the lower-layer contents of that directory.
- Find the upperdir: `docker inspect -f '{{.GraphDriver.Data.UpperDir}}' <container>`

> `docker diff` **shows** the upperdir. `docker commit` **turns** the upperdir into a new image layer.

---

## `docker diff`

**Purpose:** Lists filesystem changes in a container compared to its image.

```bash
docker diff <container>
```

| Symbol | Meaning |
|---|---|
| `A` | Added |
| `C` | Changed (parent dirs of any change also show as `C`) |
| `D` | Deleted |

**Internals:**
- The CLI calls `GET /containers/{id}/changes`, and the daemon calls the storage driver's `Changes()`.
- **overlay2 (fast path):** only walks upperdir.
  - File in upperdir that also exists in lower: `C`
  - File only in upperdir: `A`
  - Whiteout: `D`
- **vfs and similar (naive diff):** walks both trees and compares mode, size, mtime, uid/gid. Slower.

**Key points:**
- Volumes and bind mounts are **not** included.
- `/etc/hosts`, `/etc/resolv.conf` and `/etc/hostname` are bind mounts, so they are excluded.
- Works on **stopped** containers too, because the layer exists until `docker rm`.
- A metadata-only change (e.g. `chmod`) still triggers copy-up and shows as `C`.

**Use cases:**
1. **Security / forensics:** detect suspicious files or tampering.
   ```bash
   docker diff app | grep -E '^(A|C) /(bin|usr/bin|etc|tmp|root)'
   ```
2. **Preparing `--read-only`:** find where the app writes, then add `tmpfs` or volumes for those paths.
   ```bash
   docker run --read-only --tmpfs /var/cache/nginx --tmpfs /var/run nginx
   ```
3. **Disk growth debugging:** when `docker ps -s` shows a large container size, find logs or data that should be on a volume.
4. **Reverse-engineering a manual install:** see what an installer changed, then move it to a Dockerfile.
5. **Immutability checks:** in CI or audits, verify the app doesn't write outside allowed paths.

---

## `docker commit`

**Purpose:** Creates a new image from a container's current filesystem state.

```bash
docker commit [OPTIONS] CONTAINER [REPO[:TAG]]
```

**Main flags:**
- `-m`: commit message (shows in `docker history`)
- `-a`: author
- `-c` / `--change`: apply Dockerfile instructions. Allowed: `CMD`, `ENTRYPOINT`, `ENV`, `EXPOSE`, `LABEL`, `USER`, `VOLUME`, `WORKDIR`, `ONBUILD`.
- `-p` / `--pause`: default `true`. Freezes the container (cgroup freezer) for a consistent snapshot.

```bash
docker commit -a "zahra" -m "add curl" tmp myubuntu:curl
docker commit -c 'CMD ["nginx","-g","daemon off;"]' -c 'EXPOSE 8080' web myweb:v1
```

**Internals:**
1. Pause the container (if `-p`).
2. The storage driver's `Diff()` creates a **tar stream** of upperdir.
   - Deleted file is stored as `.wh.<name>`.
   - Opaque dir is stored as `.wh..wh..opq`.
3. SHA256 of the tar gives the **diffID**, and a new layer is registered.
4. A new **image config** is built:
   - `rootfs.diff_ids` = base layers + new layer
   - `config` is copied from the container, then `--change` is applied
   - a new `history` entry is added
5. SHA256 of the config gives the **Image ID**, and the tag is applied.
6. Unpause the container.

**NOT included in the image:**
- ❌ Volume data. For example, committing a MySQL container does **not** save `/var/lib/mysql`.
- ❌ Running processes and memory. For that, use `docker checkpoint` (CRIU).
- ❌ Runtime settings: `-p`, `--network`, resource limits, bind mounts.

**✅ Good use cases:**
1. **Incident snapshot / forensics:** preserve a broken container before restarting it.
   ```bash
   docker commit -m "incident" broken-app evidence/app:1
   docker save evidence/app:1 | gzip > incident.tar.gz
   ```
2. **Debugging a crashing container:**
   ```bash
   docker commit crashed debug:1
   docker run -it --rm --entrypoint sh debug:1
   ```
3. **Quick experiments:** checkpoint your progress while testing.
4. **Legacy software** with interactive or GUI installers.
5. **Learning:** understand how images and layers work.

**❌ Anti-patterns (don't use for production images):**
- Not reproducible: no source of truth, unlike a Dockerfile.
- Bloated images: caches, temp files, shell history.
- Secret leakage: `~/.bash_history`, `~/.ssh`, typed passwords.
- No layer caching, and hard to rebuild on a new base image (security patches).
- No review, audit or version control.
- Not suitable for database backups (volumes are excluded).

> 💡 The legacy Docker builder (pre-BuildKit) ran each `RUN` step as container → execute → commit. BuildKit uses snapshotters directly.

---

## Combined Workflow
```bash
docker run -it --name lab debian:12 bash      # 1. manual install / experiment
docker diff lab | grep -v '^C' > changes.txt  # 2. see what changed
docker commit -m "checkpoint" lab lab:wip     # 3. temporary snapshot
# 4. write a clean Dockerfile from changes.txt, then docker build
```

## Summary
- **`docker diff`** is an observation tool for debugging, security, understanding app behavior and preparing `--read-only`. Safe and very useful.
- **`docker commit`** is a snapshot tool for forensics, debugging and experiments. Always build production images with a **Dockerfile**.



---

# `docker build --no-cache` vs `--pull`

**Basic syntax:**
```bash
docker build -t <name>:<tag> <context-path>
docker build -t myapp:1.0 .
```

## How the build cache works
- `FROM`: uses the **local** base image if it exists.
- `RUN`: cache key = **command text only**. External changes (internet, apt repos) are not detected.
- `COPY` / `ADD`: cache key = **file content checksums**.
- One cache miss → **all following steps** are rebuilt.

## `--no-cache`
- **What it does:** ignores the build cache and re-executes **every** instruction.
- **Does NOT** re-pull the base image (`FROM` uses the local copy).
- **Use when:**
  - `RUN apt-get update` / `apk add` is cached and packages are outdated
  - `RUN curl` / `git clone` must fetch the latest content
  - debugging suspected stale or broken cache layers
  - making clean release builds
- **Cost:** slow, so don't use it for daily dev builds.

## `--pull`
- **What it does:** always checks the registry for a newer version of the `FROM` image.
- **Cache is still used.** If the base image changed, the following layers rebuild automatically.
- **Use when:**
  - mutable tags (`python:3.12`, `node:20`, `ubuntu:24.04`) receive security patches
  - running CI/CD, so every runner uses the same up-to-date base
  - running scheduled rebuilds
- **Cost:** needs registry access (network, Docker Hub rate limits).

## Comparison
| | `--no-cache` | `--pull` |
|---|---|---|
| Disables layer cache | ✅ | ❌ |
| Fetches newest base image | ❌ | ✅ |
| Speed | slow | fast (if base unchanged) |
| Main goal | fresh build steps | fresh base image |

## Both together, for a fully fresh build
```bash
docker build --pull --no-cache -t myapp:1.0 .
```
Use for releases, nightly builds and CVE rebuilds.

## Finer-grained alternatives
- `--no-cache-filter <stage>`: skip the cache for a specific stage only (BuildKit).
- Cache-bust with `ARG`:
  ```dockerfile
  ARG CACHEBUST=1
  RUN git clone https://github.com/x/y.git
  ```
  ```bash
  docker build --build-arg CACHEBUST=$(date +%s) .
  ```
- Code changes don't need `--no-cache`, because `COPY` detects them via checksums.

## Key takeaway
> `--no-cache` means **fresh build steps**. `--pull` means **fresh base image**.
> Only `--no-cache` actually disables the cache.

---


برداشت من از «داک انگ» این بود که مستند `docker history` را به انگلیسی برای جزوه‌ات می‌خواهی، مثل نکته‌های قبلی. اگر منظورت چیز دیگری بود بگو.

---


#  `docker history`

## Purpose
Shows the **build history of an image**: each step that created it, the instruction used, and the size it added.

## Syntax
```bash
docker history [OPTIONS] IMAGE
docker image history [OPTIONS] IMAGE   # same command
```

## Example
```bash
docker history nginx:latest
```
```
IMAGE          CREATED       CREATED BY                                      SIZE      COMMENT
a8758716bb6a   2 weeks ago   CMD ["nginx" "-g" "daemon off;"]                0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   EXPOSE map[80/tcp:{}]                           0B        buildkit.dockerfile.v0
<missing>      2 weeks ago   RUN /bin/sh -c set -x && apt-get update ...     112MB     buildkit.dockerfile.v0
<missing>      3 weeks ago   /bin/sh -c #(nop) ADD file:... in /             74.8MB
```
- The order is **newest first**: the top row is the last Dockerfile step.

## Output Columns
| Column | Meaning |
|---|---|
| `IMAGE` | Image ID of that step. `<missing>` if it wasn't built locally |
| `CREATED` | When the step was built |
| `CREATED BY` | The instruction / command that created the step |
| `SIZE` | Size added by this step (uncompressed) |
| `COMMENT` | Builder info (e.g. `buildkit.dockerfile.v0`) or a `docker commit -m` message |


## Key Points / Gotchas
- `0B` means a metadata step, not a filesystem layer.
- `<missing>` means the step was built on another machine (pulled image). It is **normal, not an error**.
- **Multi-stage builds:** only the **final stage** appears. Earlier stages are not in the history.
- History is **metadata written by the builder**. It can be incomplete or edited, so don't treat it as proof.
- ⚠️ **Secrets leak:** `ARG`/`ENV` values and commands containing tokens are visible in `CREATED BY`. Use `RUN --mount=type=secret` instead.
- Deleting a file in a later layer does **not** shrink the image. The earlier layer still contains it, and history shows that size.

## Use Cases
1. **Understand how an image was built**, roughly reconstructing a Dockerfile without the source.
   ```bash
   docker history --no-trunc --format "{{.CreatedBy}}" myimg
   ```
2. **Optimize image size:** find the biggest layers.
   ```bash
   docker history --format "{{.Size}}\t{{.CreatedBy}}" myimg | sort -h -r | head
   ```
3. **Security audit:** check for leaked passwords, tokens, or suspicious `curl | sh` commands.
   ```bash
   docker history --no-trunc myimg | grep -iE 'pass|token|secret|key'
   ```
4. **Check the base image and build tool** (BuildKit vs legacy, or `docker commit`).
5. **Compare two versions** of an image to see which steps changed.

## Summary
> `docker history` = **"how was this image built, and which step made it big?"**
> Local, metadata-based. Watch out for `0B`, `<missing>` and leaked secrets.

---

note: every line in Dockerfile will be translated to a layer in docker image

---

# Shell form vs Exec form

```dockerfile
RUN apt-get install figlet              # shell form
RUN ["apt-get", "install", "figlet"]    # exec form (JSON array)
```

| | Shell form | Exec form |
|---|---|---|
| Actually runs | `/bin/sh -c "apt-get install figlet"` | `execve("apt-get", [...])`, no shell |
| `docker history` | `/bin/sh -c apt-get install figlet` | `apt-get install figlet` |
| `$VAR` expansion | ✅ | ❌ |
| `&&`, `\|`, `>`, `*` | ✅ | ❌ |
| Needs `/bin/sh` in image | ✅ yes | ❌ no (works on scratch/distroless) |
| Syntax | plain string | valid JSON, **double quotes only** |

- The shell prefix comes from the `SHELL` instruction (default `["/bin/sh","-c"]`).
- Need shell features in exec form? Call the shell explicitly: `RUN ["sh", "-c", "echo $HOME"]`.
- **Best practice:**
  - `RUN` uses **shell form** (chaining, variables, cleanup).
  - `CMD` / `ENTRYPOINT` use **exec form**, so the app is PID 1 and receives signals (graceful `docker stop`).
- `history` shows exactly what was executed, which is why the `/bin/sh -c` prefix appears only for shell form.

---

`docker system prune`
Removes unused Docker resources to free up disk space,
including stopped containers, unused networks,
dangling images, and unused build cache.

-a: Removes all unused images, not just dangling images.
--volumes: Also removes unused anonymous volumes.


| Command | Description |
|---|---|
| `docker container prune` | Removes stopped containers. |
| `docker image prune` | Removes unused images. |
| `docker volume prune` | Removes unused volumes. |
| `docker network prune` | Removes unused networks. |
| `docker system prune` | Removes multiple types of unused Docker resources. |

---

### CMD: the default command
what should run inside container when it started

### Entrypoint: the fixed executable
let us define a base command to execute in container

• Arguments from docker run are appended after it; they do not replace it.
• To change it you must use docker run --entrypoint <program> ....


## CMD vs ENTRYPOINT
Both set what runs when a container starts. CMD is a default that docker run arguments replace. ENTRYPOINT is the fixed program, and docker run arguments are appended to it.

• If a Dockerfile has several CMD lines, only the last one counts. same thing for entrypoint
• Anything after the image name in docker run replaces the CMD completely.
• CMD Sets the default command or arguments for the container.


#### Using both together
ENTRYPOINT is the executable and CMD gives its default arguments. The final command is ENTRYPOINT + CMD, and docker run arguments replace only the CMD part.

```
FROM golang:1.23 AS build
# ... build steps ...
ENTRYPOINT ["/app/server"]
CMD ["--port=8080"]
```

docker run myimg                 # runs: /app/server --port=8080
docker run myimg --port=9000     # runs: /app/server --port=9000


### Exec form vs shell form
Always prefer the exec form.

![alt text](image.png)
![alt text](image-1.png)

---

important and interesting point \
in Dockerfile you can not access to files and directories outside of build context
for example this line does not work in Dockerfile:

COPY /tmp/sample.txt .

---

### Docker image layers: deleting files doesn't shrink the image

Each instruction in a Dockerfile (`RUN`, `COPY`, `ADD`) creates a new **read-only layer**. Layers are stacked, and the final image is the sum of all of them.

If you add a file in one layer and delete it in a later layer, **the image size does not go down**. The file still exists in the earlier layer. The later layer only adds a "whiteout" marker that hides it from the container's view.

You can see this with `docker history <image>`: the layer that added the file still shows its full size.

**Bad: the cache stays in the image**
```dockerfile
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*
```
The package lists downloaded in the first layer are still stored in that layer, even though the third layer deletes them.

**Good: install and clean up in a single `RUN`**
```dockerfile
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
```
The temporary files are created and removed inside the same layer, so they never get saved into the image.

**Rule of thumb:** any temporary files (package caches, downloaded archives, build artifacts) must be removed **in the same `RUN` instruction** that created them. For larger cleanups, use **multi-stage builds**, which copy only the final output into a clean image.

---

```
docker top <container_id>
```

list the processes running in a container

shows the processes running inside a container, as seen from the host. Despite the name, it does not run the top command inside the container.

---


`docker exec <container_id> ps faux`
list processes from inside a container

runs the Linux ps faux command inside the container and shows the processes as the container sees them.

![alt text](image-2.png)

---

### `docker stop` vs `docker kill`

| | `docker stop` | `docker kill` |
|---|---|---|
| Default signal | `SIGTERM`, then `SIGKILL` after a timeout | `SIGKILL` immediately |
| Graceful shutdown? | Yes (10 seconds by default) | No |
| Analogy | Shutting down a computer from the menu | Pulling the power cord |

#### `docker stop`: graceful shutdown

```bash
docker stop <container_id>
docker stop -t 30 <container_id>   # wait 30s instead of 10s
```

1. Sends `SIGTERM` to the container's main process (PID 1), asking it to exit.
2. The app gets time to clean up: finish in-flight requests, close DB connections, save data.
3. If it hasn't exited after **10 seconds**, Docker sends `SIGKILL` and forces it to stop.

#### `docker kill`: immediate stop

```bash
docker kill <container_id>
docker kill -s SIGHUP <container_id>   # send any signal
```

- Sends `SIGKILL` by default. It **cannot be caught or ignored**: the kernel ends the process right away, with no cleanup.
- With `-s` you can send any signal, so it doesn't always kill. For example, `SIGHUP` tells nginx to reload its config.

#### When to use which

- **`docker stop`**: the normal, default choice.
- **`docker kill`**: when a container is stuck and doesn't respond to `stop`, or when you need to send a specific signal.

#### Gotcha: `docker stop` takes exactly 10 seconds

This means the app never handled `SIGTERM`, so Docker had to wait and then send `SIGKILL`. There are two common causes.

**1. Shell form in the Dockerfile:**
```dockerfile
CMD ./app        # Bad: sh becomes PID 1 and doesn't forward signals to app
CMD ["./app"]    # Good: app itself is PID 1 and receives SIGTERM
```

**2. The app doesn't handle the signal.** Graceful shutdown in Go:
```go
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
defer stop()

go server.ListenAndServe()

<-ctx.Done() // wait for SIGTERM from docker stop
shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
server.Shutdown(shutdownCtx) // let in-flight requests finish
```

---


### APT cache in Docker images

#### 1. Package lists: `/var/lib/apt/lists/`

- **Created by:** `apt-get update`
- **What it is:** the index of all packages available in the repositories (names, versions, dependencies, download URLs). Think of it as a store catalog.
- **Size:** usually tens of MB.
- **Grows per package?** **No.** It is downloaded once per `update`, no matter how many packages you install afterwards.
- **Why delete it in Docker?** It's not needed after installation and only adds size. It also goes **stale** quickly, since repositories change all the time. Anyone installing packages later must run `apt-get update` again anyway.

#### 2. Downloaded `.deb` files: `/var/cache/apt/archives/`

- **Created by:** `apt-get install`
- **What it is:** the actual package files (e.g. `curl_8.x_amd64.deb`). APT downloads them first, then installs from them.
- **Grows per package?** **Yes.** One `.deb` file for each package and each of its dependencies.
- **On a normal Linux machine:** these files stay after installation and can grow to several GB over time. Clean them with:
  ```bash
  sudo apt-get clean
  ```
- **In Docker:** official Debian/Ubuntu images include `/etc/apt/apt.conf.d/docker-clean`, which deletes `.deb` files automatically after each install. Adding `apt-get clean` anyway is a common safety habit.

#### 3. The recommended Dockerfile pattern

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*
```

| Part | Purpose |
|---|---|
| `apt-get update` | Download the package lists |
| `--no-install-recommends` | Install only required dependencies, not "recommended" extras (can save tens of MB) |
| `apt-get clean` | Delete downloaded `.deb` files |
| `rm -rf /var/lib/apt/lists/*` | Delete the package lists |

**Why all in one `RUN`?** Each `RUN` creates a layer. A file added in one layer and deleted in a later layer **still takes up space** in the image, because it remains stored in the earlier layer. Cleanup only saves space if it happens **in the same layer** that created the files.

#### 4. Why `update` and `install` must be in the same `RUN` (layer cache problem)

Besides image size, there is a second reason: **Docker's build cache**.

```dockerfile
RUN apt-get update               # Bad: this layer gets cached
RUN apt-get install -y curl git  # changing this line later...
```

If you later edit the `install` line, Docker reuses the **cached** `update` layer, so `update` does **not** run again. `install` then uses package lists that may be months old and can fail with `404 Not Found`, because those package versions are no longer in the repository.

With `update` and `install` in the same `RUN`, any change to the package list re-runs `update` as well, so the lists are always fresh.

---

### `CMD ["./app"]` vs `CMD exec ./app`


**Exec form:**
```dockerfile
CMD ["./app"]
```
Docker runs `./app` directly, with no shell. `app` becomes **PID 1**.

**Shell form with `exec`:**
```dockerfile
CMD exec ./app
```
Docker runs `/bin/sh -c "exec ./app"`. `sh` starts as PID 1, then `exec` **replaces** the shell process with `app`. So `app` ends up as PID 1 too.

**Why it matters (signals):**
```dockerfile
CMD ./app        # Bad: sh stays PID 1, SIGTERM never reaches app
CMD exec ./app   # Good: sh is replaced by app
CMD ["./app"]    # Good: no shell at all
```

| | `CMD ["./app"]` | `CMD exec ./app` |
|---|---|---|
| Final PID 1 | `app` | `app` (after replacing sh) |
| Receives `SIGTERM`? | Yes | Yes |
| Needs `/bin/sh` in image? | **No** | **Yes** |
| Works on `scratch` / `distroless`? | Yes | **No** |
| Expands env vars like `$PORT`? | **No** | Yes |

**When to use which:**
- **`CMD ["./app"]`**: the default choice. The only option for minimal Go images (`scratch`, `distroless`).
- **`CMD exec ./app ...`**: when you need shell features, such as variable expansion:
  ```dockerfile
  CMD exec ./app --port=$PORT
  ```

  ---

  ### Docker: `--name` vs `--net-alias`

- **`--name`**: Must be unique across the entire Docker Engine. Two containers cannot have the same name, even if they belong to different networks.
- **`--net-alias`**: Does not need to be unique. It is scoped to a Docker network, so multiple containers can share the same alias, even within the same network.
`
**Key takeaway:**
- `--name` identifies a specific container.
- `--net-alias` provides a network-level DNS name for service discovery.
- Multiple containers sharing an alias can have their IP addresses returned by Docker's internal DNS.

**Use case:** Service discovery in microservice architectures, allowing services to communicate using logical names instead of hardcoded IP addresses.

---

# Docker Compose: Build vs. Recreate

## Image vs. Container
- An image is a template containing application code, dependencies, and runtime.
- A container is an instance of an image with its own environment variables, network settings, and mounted volumes.

## Environment Variables
- `.env` stores configuration values.
- `environment` or `env_file` in Docker Compose passes variables into the container.
- Changing `.env` does not update an existing container's environment. The container must be recreated.

## Docker Compose Flags
- `-d`: Runs containers in the background.
- `--build`: Builds images before starting containers.
- `--force-recreate`: Recreates containers even if their configuration or image has not changed.

## When to Use Each Command

- Source code or Dockerfile changes:
  `docker compose up -d --build`

- Environment variables or Compose configuration changes:
  `docker compose up -d`

- Force container recreation:
  `docker compose up -d --force-recreate`

## Important Notes
- Docker Compose automatically recreates containers when it detects configuration or image changes.
- `--force-recreate` is usually unnecessary.
- `docker compose restart` does not apply new environment variables.
- Recreating a container preserves mounted volumes and bind mounts, but not its in-memory state.

---

