go get برای اضافه‌کردن یا تغییر dependencyهای module فعلی است، در حالی که go install برای build و نصب‌کردن executableهای Go، مخصوصاً CLI toolها، استفاده می‌شود.


---

حتماً. این نسخه برای کپی مستقیم داخل نوت مناسبه:

## اجرای `migrate` با Docker به‌جای نصب روی سیستم

در این پروژه، ابزار CLI مربوط به `golang-migrate` مستقیماً روی سیستم Host نصب نشده است.

یعنی به‌جای اینکه مثلاً با:

```bash
go install github.com/golang-migrate/migrate/v4/cmd/migrate@v4.17.0
```

یک executable مثل:

```text
migrate
```

روی سیستم نصب شود، از Docker Image آماده‌ی آن استفاده شده:

```text
migrate/migrate:v4.17.0
```

هر بار که به `migrate` نیاز داریم، یک Container موقت از این Image ساخته می‌شود:

```bash
docker run --rm migrate/migrate:v4.17.0 ...
```

روند کلی:

```text
Docker Image
migrate/migrate:v4.17.0
        ↓
docker run
        ↓
ساخت Container موقت
        ↓
اجرای migrate CLI
        ↓
پایان Command
        ↓
حذف Container به دلیل --rm
```

بنابراین `migrate` روی Host نصب نیست؛ executable آن داخل Docker Image قرار دارد و داخل Container اجرا می‌شود.

### مزیت این روش

نیازی به نصب `migrate` روی سیستم نیست و نسخه‌ی ابزار نیز دقیقاً مشخص است:

```text
v4.17.0
```

در نتیجه اعضای تیم می‌توانند از همان نسخه‌ی مشخص استفاده کنند.

---

## اجرای Commandهای migrate بدون ورود به Container

برای اجرای دستورهای `migrate` لازم نیست ابتدا وارد Container شویم.

مثلاً نیازی نیست این کار را انجام دهیم:

```bash
docker run ...
```

بعد وارد shell کانتینر شویم و داخل آن بنویسیم:

```bash
migrate create ...
```

بلکه Command موردنظر مستقیماً هنگام `docker run` به Container داده می‌شود.

مثلاً:

```bash
docker run --rm \
  --volume "$(pwd)/db:/db" \
  migrate/migrate:v4.17.0 \
  create -ext sql -dir /db/migrations add_users_table
```

در این دستور:

```bash
docker run --rm ...
```

مربوط به Docker است.

این:

```text
migrate/migrate:v4.17.0
```

Docker Image است.

و قسمت بعد از Image:

```bash
create -ext sql -dir /db/migrations add_users_table
```

دستور و آرگومان‌های خود CLI مربوط به `migrate` هستند.

یعنی از نظر مفهومی:

```text
docker run
    ↓
Container ساخته می‌شود
    ↓
داخل Container:
migrate create -ext sql -dir /db/migrations add_users_table
    ↓
Command تمام می‌شود
    ↓
Container حذف می‌شود
```

---

## مثال اجرای Migration

برای اجرای Migrationها نیز دوباره یک Container موقت جدید ساخته می‌شود:

```bash
docker run --rm \
  --network host \
  --volume ./db:/db \
  migrate/migrate:v4.17.0 \
  -path=/db/migrations \
  -database "mysql://root:password@tcp(localhost:3306)/ecomm" \
  up
```

در اینجا دستور اصلی `migrate` تقریباً این است:

```bash
migrate \
  -path=/db/migrations \
  -database "mysql://root:password@tcp(localhost:3306)/ecomm" \
  up
```

ولی به‌جای اینکه `migrate` روی Host نصب شده باشد، این دستور داخل Container اجرا می‌شود.

---

## نکته مهم درباره `docker run`

هر بار که چنین دستوری اجرا می‌شود:

```bash
docker run --rm migrate/migrate:v4.17.0 ...
```

یک **Container جدید** ساخته می‌شود.

مثلاً:

```text
Command اول:
docker run ... create ...
↓
Container A ساخته می‌شود
↓
create اجرا می‌شود
↓
Container A حذف می‌شود


Command دوم:
docker run ... up
↓
Container B ساخته می‌شود
↓
up اجرا می‌شود
↓
Container B حذف می‌شود
```

پس یک Container دائمی برای `migrate` وجود ندارد.

---

## چرا از `docker exec` استفاده نشده؟

`docker exec` زمانی استفاده می‌شود که یک Container از قبل وجود داشته باشد و در حال اجرا باشد:

```bash
docker exec <container> <command>
```

مثلاً MySQL یک Container در حال اجرا دارد:

```text
ecomm-mysql
```

پس می‌توان داخل آن دستور اجرا کرد:

```bash
docker exec ecomm-mysql ...
```

اما Container مربوط به `migrate` موقتی است.

یعنی:

```text
migrate container
↓
ساخته می‌شود
↓
Command اجرا می‌شود
↓
سریعاً متوقف می‌شود
↓
حذف می‌شود
```

پس معمولاً اصلاً Container دائمی‌ای وجود ندارد که بعداً بخواهیم با:

```bash
docker exec
```

داخل آن Command اجرا کنیم.

---

### خلاصه نهایی

```text
migrate روی Host نصب نشده است.

به‌جای:
go install migrate
↓
migrate executable روی Host

از این استفاده شده:
docker run migrate/migrate:v4.17.0
↓
اجرای migrate داخل Container موقت
```

و:

```text
برای هر migrate command:

docker run ...
      ↓
ساخت Container موقت
      ↓
اجرای مستقیم Command داخل Container
      ↓
پایان Command
      ↓
حذف Container (--rm)
```

بنابراین نیازی نیست وارد Container شویم؛ Commandهای `migrate` مستقیماً در همان `docker run` ارسال و اجرا می‌شوند.

---


use `go fmt .` command to format all files in go project

---

## Summary: Higher-Order Functions in Go

- **Definition:** A function that **takes** another function as input, **returns** a function, or both.
- **Why Go allows it:** Functions are **first-class values**. You can store them in variables, pass them to other functions, and return them.
- **Case 1, function as input:**
  ```go
  func apply(nums []int, f func(int) int) []int
  ```
  The caller decides *what to do*. `apply` handles *how to loop*.
- **Case 2, function as output:**
  ```go
  func multiplier(n int) func(int) int
  ```
  Builds a new function and returns it.
- **Closure:** The returned function **remembers** variables from where it was created, even after the outer function has finished.
- **Common uses:**
  - Sorting: `sort.Slice(s, func(i, j int) bool {...})`
  - HTTP handlers: `http.HandleFunc("/", handler)`
  - **Middleware:** takes a handler and returns a wrapped version of it, for things like logging or auth.
  - **Telegram/Bale bots:** registering a handler for each command, e.g. `bot.Handle("/start", func...)`
  - **Generics:** reusable `Map`, `Filter` and `Reduce` helpers.
- **Main benefit:** Keeps *behavior* separate from *structure*, so you write less repeated code and can reuse more of it.
- **One line to remember:** A higher-order function treats a function like data.

---

The -race flag enables Go's Race Detector to detect data races caused by concurrent access to shared memory. It adds runtime overhead.

Example:
go run -race main.go
go test -race ./...

---

## Closures and Anonymous Functions in Go

### 1. Anonymous Functions

An anonymous function is a function that does not have a name. It can be assigned to a variable or executed immediately.

```go
func main() {
    sayHello := func() {
        fmt.Println("Hello")
    }

    sayHello()
}
```

### 2. Closures

A closure is a function that captures variables from its surrounding lexical scope.

In Go, a closure can access and modify variables defined outside its own body.

```go
func main() {
    x := 10

    f := func() {
        x++
    }

    f()
    f()
    f()

    fmt.Println(x) // 13
}
```

**Why is the output 13?**

- The variable `x` is initially 10.
- The anonymous function captures the outer variable `x`.
- Each function call increments the same variable.
- After three calls, `x` becomes 13.

### 3. Important Characteristics

- A closure retains access to captured variables even after the outer function returns, as long as the closure remains reachable.
- Closures capture variables, not simply copies of their values.
- Multiple closures can share and modify the same captured variable.
- Captured variables remain alive as long as they are needed.

### 4. Anonymous Function vs. Closure

- **Anonymous Function:** Describes a function without a name.
- **Closure:** Describes a function together with its access to variables from its surrounding scope.

**Important:** An anonymous function can be a closure, but it does not necessarily have to be one.

---



### **Go Language Version vs. Go Toolchain**

The `go.mod` file can specify two different version directives:

```
module myproject

go 1.21
toolchain go1.23.4
```

- `go 1.21`**&#x20;(Language Version):** Specifies the minimum required Go version and determines the language semantics that apply to the module, including language features and version-specific behavior.
- `toolchain go1.23.4`**&#x20;(Toolchain Version):** Specifies the suggested version of the Go toolchain for working with the module. The toolchain includes the compiler, linker, and other official Go development tools.

**Important points:**

- The language version and the actual toolchain version do not have to be identical.
- The toolchain can be newer than the language version, but it cannot be older than the minimum required Go version.
- The `toolchain` directive specifies a preferred version, not a strictly enforced exact version.
- Go can automatically download and select an appropriate toolchain if automatic toolchain switching is enabled.

**Example — Loop Variable Semantics:**

Even when using the Go 1.23.4 toolchain, a module declaring `go 1.21` retains the old loop variable semantics. Changing the language version to `go 1.22` enables the new per-iteration variable semantics for loop variables declared within the loop.

This mechanism ensures backward compatibility with older Go projects.

---

### Protecting a Critical Section with `defer` in Go

```go
func increment() {
    mu.Lock()
    defer mu.Unlock()

    counter++
}
```

`mu.Lock()` acquires the mutex. `defer mu.Unlock()` schedules the unlock for when `increment` returns, including an early return. **The mutex stays locked from the moment `mu.Lock()` succeeds until the deferred `mu.Unlock()` runs.** In this example, `counter++` is the critical section.

While the mutex is held, any other goroutine that calls `Lock()` on **the same mutex** must wait. To protect `counter`, every goroutine that reads or writes it must follow the same locking rule.


---


### `time.NewTicker()`**&#x20;in Go**

The `time.NewTicker()` function creates a ticker that sends a signal at regular time intervals through its channel (`ticker.C`).

```
ticker := time.NewTicker(time.Second)
defer ticker.Stop()
```

- `time.NewTicker(time.Second)` creates a ticker that generates a tick every second.
- `ticker.C` is a channel through which the ticker sends time values at regular intervals.
- `defer ticker.Stop()` ensures that the ticker stops when the enclosing function returns, preventing unnecessary activity.

### **Example**

```
func worker(stopCh <-chan struct{}) {
    ticker := time.NewTicker(time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            fmt.Println("Checking system...")

        case <-stopCh:
            return
        }
    }
}
```

In this example, the worker performs an operation every second until it receives a cancellation signal through `stopCh`.

**Note:** A ticker does not execute a task automatically. It only sends time values through its channel. The receiving goroutine is responsible for executing the task. If the receiver is too slow, the ticker may drop ticks.

### **Comparison**

| Function           | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| `time.Sleep()`     | Pauses the current goroutine for a specified duration. |
| `time.NewTimer()`  | Sends a time value once after a specified duration.    |
| `time.NewTicker()` | Sends time values repeatedly at regular intervals.     |

**Common use cases:** Periodic tasks, health checks, background workers, heartbeats, and distributed systems such as Raft.

---

Atomicity means that an operation, even if it consists of multiple instructions, appears as a single, indivisible operation to other goroutines. A mutex can provide atomicity by preventing other goroutines that use the same mutex from accessing the protected shared state while the operation is in progress. Atomicity does not mean that the executing goroutine cannot be paused by the scheduler.

---

A Data Race is a specific type of concurrency bug involving unsynchronized access to shared memory, whereas a Race Condition is a broader problem in which the program's correctness depends on the timing or ordering of concurrent operations.

---
---

# Go Pointers — Representing Optional Values

## 1. Zero Values in Go

In Go, every type has a default value called its **Zero Value**. When you declare a variable without initializing it, Go automatically assigns its zero value.

| Type | Zero Value | Can be `nil`? |
|---|---|---|
| `int` | `0` | No |
| `uint64` | `0` | No |
| `float64` | `0.0` | No |
| `string` | `""` | No |
| `bool` | `false` | No |
| Pointer | `nil` | Yes |
| Slice | `nil` | Yes |
| Map | `nil` | Yes |
| Channel | `nil` | Yes |
| Function | `nil` | Yes |
| Interface | `nil` | Yes |

For example,

```go
var age int
var name string
var active bool

fmt.Println(age)    // 0
fmt.Println(name)   // ""
fmt.Println(active) // false
```

## 2. Why Can't We Assign `nil` to an Integer?

An integer variable can only hold integer values. Since `nil` is not an integer, the Go compiler prevents us from assigning it to an integer variable.

```go
var userID uint64

userID = 123 // Valid
userID = 0   // Valid
userID = nil // Compilation error
```

The compiler returns the following error.

```text
cannot use nil as uint64 value in assignment
```

## 3. Why Can Pointers Be `nil`?

A pointer holds the memory address of a value. A pointer can also represent the absence of a value by holding `nil`.

```go
var userID *uint64

fmt.Println(userID) // <nil>

id := uint64(123)

userID = &id

fmt.Println(*userID) // 123

userID = nil

fmt.Println(userID) // <nil>
```

Remember these three important concepts.

- `*uint64` declares a pointer to a `uint64` value.
- `&id` returns the memory address of `id`.
- `*userID` retrieves the value stored at the address held by `userID`.

**Important:** Always make sure a pointer is non-nil before dereferencing it. Dereferencing a nil pointer causes a runtime panic.

```go
if userID != nil {
    fmt.Println(*userID)
}
```

## 4. Using Pointers to Represent Optional Values

One of the most important use cases of pointers in Go is representing **optional values**.

Sometimes, we need to distinguish between two different situations.

- A value is explicitly set to zero.
- A value is missing or has not been provided.

Consider the following struct.

```go
type User struct {
    Age int
}
```

```go
user1 := User{Age: 0}
user2 := User{}

fmt.Println(user1.Age) // 0
fmt.Println(user2.Age) // 0
```

Both users have the same age value. We cannot determine whether the age was explicitly set to zero or was never provided.

We can solve this problem by using a pointer.

```go
type User struct {
    Age *int
}
```

```go
age := 0

user1 := User{Age: &age}
user2 := User{Age: nil}

fmt.Println(*user1.Age) // 0
fmt.Println(user2.Age)  // <nil>
```

Now we can distinguish between three different states.

| Value | Meaning |
|---|---|
| Pointer to `25` | The age is 25. |
| Pointer to `0` | The age is explicitly set to zero. |
| `nil` | The age has not been provided. |

## 5. Real-World Example — API Response

Suppose we are implementing a public leaderboard where anonymous users should have their IDs hidden.

```go
type LeaderboardResponse struct {
    Rank   uint64  `json:"rank"`
    UserID *uint64 `json:"user_id,omitempty"`
    Score  float64 `json:"score"`
}
```

### Real User

```go
id := uint64(123)

user := LeaderboardResponse{
    Rank:   1,
    UserID: &id,
    Score:  150,
}
```

JSON output

```json
{
    "rank": 1,
    "user_id": 123,
    "score": 150
}
```

### Anonymous User

```go
user := LeaderboardResponse{
    Rank:   1,
    UserID: nil,
    Score:  150,
}
```

JSON output

```json
{
    "rank": 1,
    "score": 150
}
```

The `omitempty` option tells Go's `encoding/json` package to omit the field when its pointer is `nil`.

Without `omitempty`, the JSON output would be:

```json
{
    "rank": 1,
    "user_id": null,
    "score": 150
}
```

## 6. Difference Between Value Types and Pointers with `omitempty`

| Field Type | Assigned Value | JSON Output |
|---|---|---|
| `uint64` | `0` | `"user_id": 0` |
| `uint64` with `omitempty` | `0` | Field omitted |
| `*uint64` | `nil` | `"user_id": null` |
| `*uint64` with `omitempty` | `nil` | Field omitted |
| `*uint64` with `omitempty` | Pointer to `0` | `"user_id": 0` |
| `*uint64` with `omitempty` | Pointer to `123` | `"user_id": 123` |

## Key Takeaway

**Pointers in Go are useful for representing optional values because they allow us to distinguish between a type's zero value and the absence of a value.**

Use pointers when you need to distinguish between:

- `0` and `nil`
- `false` and `nil`
- `""` and `nil`

This is particularly useful when working with REST APIs, JSON serialization, nullable database fields, and partial updates (PATCH requests).

---


