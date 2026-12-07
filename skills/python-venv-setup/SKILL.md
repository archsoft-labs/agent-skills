---
name: python-venv-setup
description: Creates a Python virtual environment in ".venv" at the project root and installs packages from requirements.txt when it exists. Use whenever setting up, recreating, or installing a Python environment in any project (e.g. "crie o venv", "instale as dependências", "setup python env"). Generic and reusable across projects.
---

# python-venv-setup

Sets up a Python virtual environment at the project root in a generic, reusable way.

## Steps

1. **Locate the project root** — use the current working directory as the project root unless the user says otherwise.

2. **Check for an existing environment** — if `.venv/` already exists at the root, ask the user before recreating it. If recreating, delete it first:
   ```bash
   rm -rf .venv
   ```

3. **Create the virtual environment** — run via the Bash tool (Git Bash on Windows):
   ```bash
   python -m venv .venv
   ```
   If `python` is not found, try `py -m venv .venv` (Windows launcher) or `python3 -m venv .venv`.

4. **Install dependencies from `requirements.txt`** — only if the file exists at the project root:
   ```bash
   if [ -f requirements.txt ]; then
     .venv/Scripts/python.exe -m pip install --upgrade pip
     .venv/Scripts/python.exe -m pip install -r requirements.txt
   fi
   ```
   Notes:
   - On Windows the interpreter is `.venv/Scripts/python.exe`; on Linux/macOS it is `.venv/bin/python`. Prefer calling the interpreter directly with `-m pip` instead of activating the environment, since activation does not persist between tool calls.
   - If there is no `requirements.txt`, skip installation and tell the user the environment was created empty.

5. **Verify** — confirm the environment works:
   ```bash
   .venv/Scripts/python.exe --version
   ```

6. **Report** — tell the user:
   - The path of the created environment (`.venv/`).
   - Which packages were installed (or that no `requirements.txt` was found).
   - How to activate it manually: Git Bash `source .venv/Scripts/activate`; PowerShell `.\.venv\Scripts\Activate.ps1`; cmd `.venv\Scripts\activate.bat`.
