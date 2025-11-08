# gyan

A Python project managed with Poetry and developed in a Conda (Miniconda) environment.

## Prerequisites
- Python (installed via Miniconda is recommended)
- Miniconda or Mambaforge
- Poetry

## Quick start
1) Create and activate a Conda environment (adjust Python version as needed):
```bash
conda create -n gyan python=3.12 -y
conda activate gyan
```

2) Install Poetry (pick one):
- Recommended (official installer, Windows PowerShell):
```powershell
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```
- Or install into the active Conda env:
```bash
pip install poetry
```

3) Configure Poetry to keep virtualenv inside the project (optional but handy):
```bash
poetry config virtualenvs.in-project true
```

4) Install dependencies:
```bash
poetry install
```

5) Run code with Poetry:
```bash
poetry run python path/to/your_script.py
# or, if you have a module entrypoint
poetry run python -m your_module
```

## Development workflow
We use a Git-flow–like model where `develop` is the main working branch.

- Base branch: `develop`
- Feature branches: branch off from `develop`
- Pull Requests: open PRs targeting `develop`

### Example commands
```bash
git fetch origin
# Ensure you have develop locally
git checkout -B develop origin/develop

# Start a feature branch
git checkout -b feature/short-description develop
# ... make changes ...

git add -A
git commit -m "feat: short description"
git push -u origin feature/short-description
# Open a PR into develop
```

Tips:
- Rebase your feature branch on top of latest `develop` before opening the PR.
- Keep commits focused; consider Conventional Commits (`feat:`, `fix:`, `docs:`, etc.).

## Testing, linting, formatting
If the project includes these tools, typical commands are:
```bash
poetry run pytest          # tests
poetry run ruff check .    # lint
poetry run black .         # format
```
Adjust to match the tools configured in this repo.

## Environment variables
Use a `.env` file for local secrets/config. `.env` and `.env.*` are ignored by Git.

## Lockfiles
Commit `poetry.lock` to ensure reproducible installs for applications.

## Troubleshooting
- If Poetry can’t find Python, ensure `conda activate gyan` ran successfully before `poetry install`.
- On Windows PowerShell, prefer the official installer for Poetry as shown above.
