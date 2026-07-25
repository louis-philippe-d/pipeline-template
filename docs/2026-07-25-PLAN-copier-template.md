# Plan: Copier Pipeline Template

## Goal
Create a Copier template that scaffolds production-grade Python pipeline projects with TDD, linting, type checking, and CLI entry points pre-configured.

## [x] Task 1: Install Copier and create template structure

### Dependencies
- Depends on: none
- Blocks: Task 2

### Files and interfaces
- `copier.yml` — Copier configuration with questions
- `template/` — Jinja2 template directory
  - `pyproject.toml.jinja` — Project packaging config
  - `src/{{ package_name }}/__init__.py.jinja`
  - `src/{{ package_name }}/cli.py.jinja` — CLI entry point
  - `tests/unit/test_cli.py.jinja` — Sample test
  - `tests/integration/test_integration.py.jinja` — Integration test placeholder
  - `Makefile.jinja` — Common tasks
  - `README.md.jinja` — Project documentation
  - `.gitignore.jinja` — Standard Python ignores
  - `docs/ACTIVE_PLAN` — Empty file for pipeline orchestration

### Implementation
1. Install copier with uv tool install
2. Create copier.yml with questions: project_name, package_name, description, author, python_version
3. Create template directory structure
4. Write Jinja2 templates for each file

### Acceptance criteria
1. `command -v copier` exits 0
2. `copier copy --defaults . /tmp/test-output` generates a valid project
3. Generated project has `pyproject.toml` with correct metadata

## [x] Task 2: Add development tooling to template

### Dependencies
- Depends on: Task 1
- Blocks: Task 3

### Files and interfaces
- `template/pyproject.toml.jinja` — Add dev dependencies (pytest, ruff, mypy)
- `template/Makefile.jinja` — Add lint, typecheck, test targets
- `template/.pre-commit-config.yaml.jinja` — Pre-commit hooks

### Implementation
1. Add pytest, pytest-cov, ruff, mypy to dev dependencies
2. Configure ruff and mypy in pyproject.toml
3. Add Makefile targets for common tasks
4. Add pre-commit config for ruff and mypy

### Acceptance criteria
1. Generated project runs `make test` successfully
2. Generated project runs `make lint` successfully
3. Generated project runs `make typecheck` successfully

## [x] Task 3: Add pipeline orchestration support

### Dependencies
- Depends on: Task 2
- Blocks: none

### Files and interfaces
- `template/docs/ACTIVE_PLAN` — Empty file
- `template/docs/README.md` — How to use pipeline orchestration
- `template/scripts/new-feature.sh.jinja` — Helper to start a new feature branch

### Implementation
1. Create docs directory with ACTIVE_PLAN placeholder
2. Write README explaining the pipeline process
3. Add helper script for branch creation

### Acceptance criteria
1. Generated project has `docs/ACTIVE_PLAN` ready for use
2. `docs/README.md` explains the 5-role pipeline

## Deviations log
