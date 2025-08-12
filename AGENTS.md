# Repository Guidelines

## Project Structure & Module Organization
- Source: `src/gtimelog/` — core modules (`main.py`, `timelog.py`, `settings.py`,
  `secrets.py`), UI files (`*.ui`, `gtimelog.css`), data (`data/` schemas), and
  translations (`po/`).
- Tests: `src/gtimelog/tests/` — `test_*.py` plus doctests in modules.
- Entrypoint: `./gtimelog` runs the app from the repo.
- Tooling/config: `Makefile`, `tox.ini`, `setup.cfg`, `.coveragerc`, `runtests`.

## Build, Test, and Development Commands
- `make run`: build runtime assets (schemas, locales) and launch `./gtimelog`.
- `./runtests` or `python -m gtimelog.tests`: run the unit test suite quickly.
- `make test` or `tox -p auto`: run tests across configured Python versions.
- `tox -e coverage` or `make coverage`: run tests with coverage (fails under 100%).
- `make flake8` / `make isort`: style and import-order checks.
- `make clean`: remove build artifacts and compiled assets.

## Coding Style & Naming Conventions
- Python 3, 4-space indentation; keep lines readable per `setup.cfg` flake8 rules.
- Names: modules and functions `snake_case`, classes `CamelCase`.
- Sort imports with isort (settings in `setup.cfg`). Keep explicit imports.
- UI logic lives in `main.py`; business logic in `timelog.py` should stay GUI-free.

## Testing Guidelines
- Framework: `unittest` + doctests. Place tests in `src/gtimelog/tests/test_*.py`.
- Run: `python -m gtimelog.tests` (used by tox). Add doctests for pure helpers.
- Coverage: enforced at 100% (`.coveragerc` excludes GUI/runtime glue). Use `freezegun` for time-sensitive tests.

## Commit & Pull Request Guidelines
- Commits: imperative mood, concise summary plus rationale. Reference issues (e.g.,
  `Fixes #123`).
- PRs: include description, linked issues, reproduction/verification steps; add
  screenshots for UI changes.
- Requirements: green CI locally (`make test flake8 isort`), update `CHANGES.rst` for
  user-visible changes, and add/adjust tests.

## Security & Configuration Tips
- Never hardcode credentials. `secrets.py` integrates with the system keyring
  (libsecret); prefer that path.
- Don’t commit generated files (`locale/`, compiled schemas). Configure paths via
  `paths.py` where needed.

