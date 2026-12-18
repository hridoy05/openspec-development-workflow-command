# JupyterLab with uv — Three Methods (Fixed & Commented)

> **Note:** Version numbers, paths, ports and tokens in the `Output (example)` blocks will differ on your machine. They are only there to show what happens after each command.

## Fixes made to the original document

| # | Problem | Fix |
|---|---------|-----|
| 1 | Step 2: after `uv tool install jupyterlab`, `jupyter lab` does **not** work (`command not found`). uv only exposes the commands of the `jupyterlab` package itself (`jupyter-lab`). The `jupyter` command comes from `jupyter-core`, which is not exposed. | Use `jupyter-lab`, or install with `--with-executables-from` |
| 2 | Step 2: `uv tool run jupyter lab` is wrong. It looks for a package called `jupyter`. | Use `uv tool run --from jupyterlab jupyter-lab` |
| 3 | Step 1: if run inside a uv project folder, uv can mix in that project's environment. | Added the `--no-project` flag |
| 4 | Step 3: `import sysprint(sys.executable)` had lost its line break and would not run. | Written as two separate lines |
| 5 | Step 3: no command for registering a project kernel in a global JupyterLab. | Added in Step 2.6 |
| 6 | Step 3: `ipykernel` was installed explicitly, but `jupyterlab` already includes it. | Removed from Step 3; kept only in Step 2.6, where it is actually needed |

---

## Step 1: Ephemeral JupyterLab (Zero-Install Method)

Uv creates a temporary environment, runs JupyterLab in it, and installs nothing permanently. Best for quick practice and small experiments.

```bash
# --no-project : if you are inside a uv project folder, do NOT mix in that
#                project's dependencies (keeps the temporary environment clean)
# --with X     : adds package X to the temporary environment for this run only
# jupyter lab  : runs after the environment is ready
uv run --no-project \
       --with jupyterlab \
       --with pandas \
       --with matplotlib \
       jupyter lab
```

```text
# Output (example)
Installed 85 packages in 1.2s          <- packages went into the temporary env (fast if cached)
[I 2026-12-16 10:00:01 ServerApp] Jupyter Server 2.x is running at:
[I 2026-12-16 10:00:01 ServerApp] http://localhost:8888/lab?token=abc123...
                                       <- open this URL in your browser to use JupyterLab
```

**To stop:** press `Ctrl + C` twice in the terminal. Both the server and the temporary environment end.

**Verify nothing was created:** there is no `.venv`, `pyproject.toml` or `uv.lock`.

```bash
ls            # no new files or folders
```

> You can add more packages the same way, e.g. `--with numpy --with scikit-learn`.

---

## Step 2: Global JupyterLab (Standalone Tool Method)

Install once, then run from any directory.

### 2.1 Install

```bash
# Installs JupyterLab into its own isolated environment and puts its
# commands on your PATH
uv tool install jupyterlab
```

```text
# Output (example)
Resolved 85 packages in 900ms
Installed 85 packages in 1.1s
 + jupyterlab==4.x.x
Installed 3 executables: jupyter-lab, jupyter-labextension, jupyter-labhub
                                       <- note: there is no plain `jupyter` command
```

### 2.2 Fix PATH

```bash
# Adds uv's tool folder (usually ~/.local/bin) to your shell config if it
# is not already on PATH
uv tool update-shell
```

```text
# Output (example)
Updated configuration file: /home/you/.bashrc
Restart your shell to apply changes
```

Then **restart your terminal**.

### 2.3 Verify

```bash
uv tool list            # shows which tools are installed
jupyter-lab --version   # correct command (not `jupyter lab`)
```

```text
# Output (example)
jupyterlab v4.x.x
- jupyter-lab
- jupyter-labextension
- jupyter-labhub

4.x.x
```

### 2.4 Start JupyterLab

```bash
jupyter-lab                                   # direct
uv tool run --from jupyterlab jupyter-lab     # alternative (also: uvx --from jupyterlab jupyter-lab)
```

### 2.5 (Optional) Make `jupyter lab` (with a space) work

```bash
# --with-executables-from : also exposes the `jupyter` command from jupyter-core
uv tool install --with-executables-from jupyter-core jupyterlab
# If uv does not recognise the flag, update uv:  uv self update
# (or check:  uv tool install --help)
```

### 2.6 Use a project's packages from global JupyterLab (register a kernel)

A global JupyterLab does not see other projects' packages automatically. Register the project's `.venv` as a kernel:

```bash
cd my-project                                  # the project from Step 3
uv add --dev ipykernel                         # the project env needs ipykernel

# --user         : register for your user only
# --name         : internal kernel name
# --display-name : the name shown in JupyterLab
uv run ipython kernel install --user \
       --name my-project \
       --display-name "Python (my-project)"
```

```text
# Output (example)
Installed kernelspec my-project in /home/you/.local/share/jupyter/kernels/my-project
```

Now, when you run the global `jupyter-lab`, the Launcher shows a **"Python (my-project)"** kernel.

```bash
jupyter kernelspec list     # lists all registered kernels (needs the `jupyter` command, see 2.5)
```

---

## Step 3: Project-Based JupyterLab (Reproducible Method)

JupyterLab, the Python interpreter and your packages all live in the same project environment. Best for AI/ML and production-oriented work.

### 3.1 Create the project

```bash
uv init my-project      # creates a new project folder
cd my-project
ls
```

```text
# Output (example)
Initialized project `my-project` at /home/you/my-project
.git  .gitignore  .python-version  README.md  main.py  pyproject.toml
```

### 3.2 Add JupyterLab

```bash
# --dev : adds it as a development dependency (not needed in production)
# jupyterlab already depends on ipykernel, so the kernel is installed
# automatically. No separate `ipykernel` install is needed here.
uv add --dev jupyterlab
```

```text
# Output (example)
Using CPython 3.x.x
Creating virtual environment at: .venv     <- the project's own environment
Resolved 90 packages in 1.5s
Installed 90 packages in 2s
 + jupyterlab==4.x.x
 + ipykernel==6.x.x                        <- came in automatically as a dependency of jupyterlab
```

> **Why no `ipykernel` here?** `ipykernel` is the package that lets Jupyter run Python code in a specific environment (it *is* the kernel). Because JupyterLab is installed inside the project, the default "Python 3 (ipykernel)" kernel already points to this project's `.venv`.
> You only need to add `ipykernel` explicitly when JupyterLab is installed somewhere else (see Step 2.6).

### 3.3 Add data science packages

```bash
uv add pandas numpy matplotlib
```

```text
# Output (example)
 + pandas==2.x.x
 + numpy==2.x.x
 + matplotlib==3.x.x
```

`pyproject.toml` now looks roughly like this:

```toml
[project]
dependencies = ["pandas", "numpy", "matplotlib"]

[dependency-groups]
dev = ["jupyterlab"]
```

### 3.4 Start JupyterLab

```bash
# uv run uses the project's .venv (no manual activation needed)
uv run jupyter lab
```

### 3.5 Verify the environment inside a notebook

Put these on **two separate lines** in a notebook cell (the original had them joined):

```python
import sys
print(sys.executable)
```

```text
# Output (example)
/home/you/my-project/.venv/bin/python     <- shows the project's .venv, so it is correct
```

If it shows `/usr/bin/python` or something else, the wrong kernel is selected. Use the Kernel menu (top right) and choose "Python 3 (ipykernel)".

Check that packages work:

```python
import pandas as pd
print(pd.__version__)
```

```text
# Output (example)
2.x.x
```

### 3.6 Reproducibility

Two important files:

- `pyproject.toml` — dependencies and project configuration
- `uv.lock` — exact resolved dependency versions

To get the identical setup on another machine (or for another developer):

```bash
git clone <your-repo> && cd my-project
uv sync        # builds .venv with exactly the versions in uv.lock
uv run jupyter lab
```

```text
# Output (example)
Using CPython 3.x.x
Creating virtual environment at: .venv
Installed 90 packages in 2s
```

---

## Comparison of the three methods

| Aspect | Step 1 | Step 2 | Step 3 |
|---|---|---|---|
| Installation | Temporary | Global tool | Project-based |
| Project required | No | No | Yes |
| Reusable | Temporary session | Yes | Specific project |
| Dependency isolation | Temporary environment | Tool environment | Project `.venv` |
| `uv.lock` | No | No | Yes |
| Start command | `uv run --no-project --with jupyterlab jupyter lab` | `jupyter-lab` | `uv run jupyter lab` |
| Best for | Quick practice | Regular practice | AI/ML projects |

## Key concepts

1. **JupyterLab:** the interface for running notebooks.
2. **Python environment:** where the Python interpreter and installed packages live.
3. **Jupyter kernel:** connects JupyterLab to a specific Python environment. The Python kernel is provided by the `ipykernel` package. It comes bundled with `jupyterlab`, so you only add it separately when JupyterLab lives outside the project (Step 2.6).

A global JupyterLab can also use other projects' kernels, but you must install `ipykernel` in each project environment and register the kernel (Step 2.6).

## Quick troubleshooting

| Problem | Solution |
|---|---|
| `jupyter: command not found` (after Step 2) | Use `jupyter-lab`, or install as in 2.5 |
| `uv: command not found` | Install uv, then restart the terminal |
| `ModuleNotFoundError: pandas` in a notebook | Wrong kernel. Check `sys.executable` as in Step 3.5 |
| Port 8888 is busy | `jupyter lab --port 8889` |
| Browser did not open | Copy the `http://localhost:8888/lab?token=...` URL from the terminal |
