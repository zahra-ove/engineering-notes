## **Git Tip: Searching Code with&#x20;**`git grep`

`git grep` is a fast way to search for text, variables, constants, or function names inside Git-tracked files.

### **Basic usage**

```
git grep -n "bugValidationMessages"
```

- `git grep`: Searches for a pattern in tracked files.
- `-n`: Displays the line number of each match.

### **Useful options**

| Command                           | Description                                   |
| --------------------------------- | --------------------------------------------- |
| `git grep -n "pattern"`           | Show matches with line numbers.               |
| `git grep -i "pattern"`           | Perform a case-insensitive search.            |
| `git grep -w "pattern"`           | Match whole words only.                       |
| `git grep -l "pattern"`           | Show only matching file names.                |
| `git grep -C 3 "pattern"`         | Show three lines before and after each match. |
| `git grep -n "pattern" -- "*.go"` | Search only Go files.                         |

### **Practical use case**

Before removing a variable, constant, or function, use `git grep` to check whether it is referenced anywhere else in the project.

If the only match is its declaration, it is likely unused and may be safe to remove.

**Note:** `git grep` searches tracked files by default, including uncommitted changes. It performs text-based searches, not semantic code analysis, so always verify before deleting code.


---

