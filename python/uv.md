# UV – Python Package and Project Manager

## 1. What is UV?
- An extremely fast Python package and project manager written in Rust.
- Developed by Astral.
- Provides functionality similar to `pip`, `venv`, `pip-tools`, and `pyenv`.
- Not just a replacement for pip; it provides unified project and dependency management.

## 2. Why UV?
- **Performance:** Faster package installation and dependency resolution.
- **Dependency Resolution:** Finds compatible versions of direct and transitive dependencies.
- **Reproducibility:** Uses `uv.lock` to ensure consistent environments across machines.
- **Unified Workflow:** Manages Python versions, virtual environments, dependencies, and projects.

## 3. Core Project Files

| File | Purpose |
|---|---|
| `pyproject.toml` | Defines project metadata and dependencies |
| `uv.lock` | Records exact resolved dependency versions |
| `.venv/` | Contains the project's virtual environment |
| `.python-version` | Specifies the project's Python version |

**Dependency types:**
- Direct dependencies: Packages explicitly added to the project.
- Transitive dependencies: Packages required by direct dependencies.

## 4. Essential Commands

### Installation
```bash
# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Linux / macOS
curl -LsSf https://astral.sh/uv/install.sh | sh

uv --version
```

### Project Initialization
```bash
uv init my-project
cd my-project
```

### Python Version Management
```bash
uv python install 3.12
uv python pin 3.12
uv python list
```

### Dependency Management
```bash
uv add fastapi openai
uv add --dev pytest
uv remove openai
uv tree
```

- `uv add`: Adds dependencies to `pyproject.toml`, updates `uv.lock`, and installs them.
- `uv add --dev`: Adds development dependencies.
- `uv remove`: Removes a dependency.
- `uv tree`: Displays the dependency tree.

### Environment Synchronization
```bash
uv sync
```
- Creates `.venv` if necessary.
- Installs dependencies from `uv.lock`.
- Synchronizes the environment with the project definition.
- Removes packages not required by the project (default behavior).

### Running Commands
```bash
uv run main.py
uv run pytest
```
- Executes commands inside the project environment.
- No manual virtual environment activation is required.

### Updating Dependencies
```bash
uv lock --upgrade
uv lock --upgrade-package fastapi
```

### Running Standalone Tools
```bash
uvx ruff check .
```
- Runs tools in isolated environments without adding them to project dependencies.

## 5. Working with Existing Projects

When cloning a UV-based project from GitHub:

```bash
git clone <repository-url>
cd <project>
uv sync
uv run main.py
```

Usually commit:
- `pyproject.toml`
- `uv.lock`
- `.python-version` (if used)

Never commit:
```gitignore
.venv/
```

## 6. UV vs. pip

UV provides two main workflows:

**Project Management (recommended for new projects):**
```bash
uv init
uv add requests
uv sync
uv run main.py
```

**pip-compatible interface (useful for existing projects):**
```bash
uv venv
uv pip install requests
uv pip install -r requirements.txt
uv pip list
uv pip freeze
uv pip check
```

## 7. Important Concepts

- `pyproject.toml` defines what the project needs.
- `uv.lock` records the exact resolved versions.
- `.venv` contains the installed packages.
- `uv sync` synchronizes the environment with the lockfile.
- `uv run` executes commands inside the project environment.
- `uvx` runs standalone development tools.
- UV's global cache allows package files to be reused across projects.

**Best Practice:** Use UV's project management workflow (`uv init`, `uv add`, `uv sync`, and `uv run`) for new Python projects to maintain reproducible and consistent environments.