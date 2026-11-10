### Code Coverage in Go

**What is code coverage?**
- A metric that shows **what percentage of your code is run by tests**.

**`-cover` flag**
- Add `-cover` to `go test` to see the coverage percentage.
  ```bash
  go test ./chapter02/calculator -cover -v
  ```
- Example output: `coverage: 100.0% of statements`

**`-coverprofile` flag**
- Saves the coverage profile to a file.
  ```bash
  go test ./chapter02/calculator -coverprofile=calcCover.out
  ```
- Creates `calcCover.out` in the current directory.

**`go tool cover -html` (visual report)**
- Opens the saved profile in your browser as a color-coded view of the source code.
  ```bash
  go tool cover -html=calcCover.out
  ```
- Colors:
  - 🟢 **covered**: lines your tests ran
  - 🔴 **not covered**: lines your tests never reached
  - ⚪ **not tracked**: lines that aren't counted, such as declarations

---

یک نکته‌ی اضافه، خارج از متن کتاب: اگر فقط درصد کاورج هر تابع رو بخوای و نخوای مرورگر باز بشه، این دستور رو بزن:

```bash
go tool cover -func=calcCover.out
```

---
---

Tests verify the functionality of your programs, while benchmarks verify the performance of
your code. You should use both in your testing strategy.


---
---

