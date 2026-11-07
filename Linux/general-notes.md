### 💡 Linux Tip: Encode a String with Base64

You can use `echo -n` together with `base64` to encode a string directly in the terminal:

```bash
echo -n "your-value" | base64
```

* `echo -n` prints the string **without adding a trailing newline**.
* `|` pipes the output of `echo` to the `base64` command.
* `base64` encodes the input into Base64 format.

**Example:**

```bash
echo -n "hello" | base64
```

Output:

```text
aGVsbG8=
```

> **Note:** Using `-n` is important because otherwise `echo` adds a newline character (`\n`) to the input, which will also be encoded.


---


# Linux Signals: SIGTERM, SIGKILL, and SIGINT

### 1. SIGTERM (Terminate)
- Requests a process to terminate gracefully.
- Allows the application to perform cleanup and release resources.
- Can be caught and handled by the application.

```bash
kill -SIGTERM 1234
```

### 2. SIGKILL (Kill)
- Forces a process to terminate immediately.
- Cannot be caught, ignored, or handled.
- Does not allow the application to perform cleanup.

```bash
kill -SIGKILL 1234
```

### 3. SIGINT (Interrupt)
- Requests a process to stop, usually due to a user interrupt.
- Commonly sent when pressing `Ctrl+C` in a terminal.
- Can be caught and handled by the application.

```bash
kill -SIGINT 1234
```

**Key Takeaway:**
- `SIGTERM`: Graceful termination request.
- `SIGKILL`: Immediate, forceful termination.
- `SIGINT`: User interrupt request.

`1234` represents the target process ID (PID).


---

`ps faux`

The ps faux command displays running processes in a tree-like structure, showing the relationships between parent and child processes.

---

### `sudo -i`

- **Purpose:** Opens an interactive login shell as the `root` user.
- `sudo`: Executes a command with another user's privileges, usually `root`.
- `-i`: Starts a login shell, loading the target user's login environment.

**Example:**

```bash
sudo -i
```

The prompt typically changes from:

```bash
zahra@ubuntu:~$
```

to:

```bash
root@ubuntu:~#
```

Verify the current user:

```bash
whoami
# Output: root
```

**Exit the root shell:**

```bash
exit
```

---

to check the exit code of last executed command: `echo $?`

---

to check all available versions of a package in all repositories:

`apt-cache madison <package_name>`

e.g.

`apt-cache madison nginx`

---

### `apt-mark hold`

Prevents a package from being automatically upgraded during normal package management operations.

```bash
sudo apt-mark hold <package-name>
```

**Related commands:**

```bash
apt-mark showhold             # List held packages
sudo apt-mark unhold <package-name>  # Allow upgrades again
dpkg -l <package-name>        # Check the installed version
```

**Note:** `apt-mark hold` does not pin a package to a specific version number. It prevents normal package upgrades until the hold is removed.

---

- find id of current user:
    `echo $(id -u)`

- find idGroup of current user:
    `echo $(id -g)`

- change owner of specific file to current user:
    `sudo chown $(id -u):$(id -g) <file_name>`

example:
![alt text](image.png)

---

### `sudo swapoff -a`
 Disables all active swap areas on the system without deleting them

---

