### how to create virtual env:
    ```
    python -m venv .venv
    ```

---

### Keyword-only Arguments in Python
Keyword-only arguments are function parameters that must be passed using their parameter names when calling a function. They cannot be passed as positional arguments.

In Python, we use a standalone * in the function definition to indicate that all parameters appearing after it are keyword-only.

```python
def run(task, *, stop_after_plan=False):
    print(f"Task: {task}")
    print(f"Stop after plan: {stop_after_plan}")
```

In this example:
- task is a positional-or-keyword parameter. It can be passed either positionally or using its name.
- stop_after_plan is a keyword-only parameter. It must always be passed using its parameter name.
- * separates positional parameters from keyword-only parameters.


#### Valid function calls:

```python
# Passing task positionally
run("Build an AI agent", stop_after_plan=True)

# Passing both arguments using their names
run(task="Build an AI agent", stop_after_plan=True)

# Using the default value (False)
run("Build an AI agent")
```


#### Invalid function call:

```python
# Raises TypeError because stop_after_plan
# is passed as a positional argument.
run("Build an AI agent", True)
```

---

### to create requirements.txt
`pip freeze > requirements.txt`

---

### installing from requirements:
`pip install -r requirements.txt`

---




