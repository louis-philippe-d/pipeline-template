# pipeline-template

A [Copier](https://copier.readthedocs.io/) template that scaffolds a production-grade Python
pipeline project. Generating from it produces a runnable Python package with:

- a `click` CLI (`process` command, `--version`, `-c config.yaml`) using `structlog` logging
  and YAML config (`template/src/{{ package_name }}/cli.py.jinja`);
- pytest unit + integration scaffolds with coverage wired in (`template/tests/…`);
- `ruff` (line-length 100, rules `E F I N UP B`) and strict `mypy` preconfigured
  (`template/pyproject.toml.jinja`);
- a `Makefile` task runner (`install/test/lint/typecheck/check/build/publish`);
- docs describing a 5-role (Planner / Executor / Reviewer / Reworker / Finisher)
  commit-driven development pipeline plus a `scripts/new-feature.sh` branch helper.

The template repo itself is 13 tracked files — `copier.yml` (7 questions), 10 Jinja2 files
under `template/`, and the original build plan + review in `docs/`. It has no runtime of its
own; nothing here executes except through Copier rendering.

## Status

- **Idle since 2026-07-25** (dated): all 8 commits landed on 2026-07-25 between 08:18 and
  08:30 EDT; the last is `942546d` "finish: remove ACTIVE_PLAN, pipeline complete".
- Built by a 3-task agent pipeline (`plan:` / `task-N:` / `review-task-N: PASS` commits;
  final verdict PASS in `docs/REVIEW.md`).
- **The repo had no root README before 2026-12-04** — this one was written then, from the
  actual repo contents.
- Known gaps: the plan promised `template/.pre-commit-config.yaml.jinja`
  (`docs/2026-07-25-PLAN-copier-template.md:45`) and a `template/docs/ACTIVE_PLAN` file
  (plan lines 23 and 65). **Neither exists in any commit** — verified with
  `git log --all -- <path>`, which is empty for both paths.

## Requirements

- **copier** — to generate projects from this template. Not installed on the host that
  wrote this README (`command -v copier` → exit 1), so real `copier copy` runs are
  unverified below.
- **uv** — the generated project's toolchain (`uv sync`, `uv run`, `uv build`). Present on
  this host but not exercised (package installs forbidden during the documentation run).
- **Python 3.10–3.12** — for *generated* projects (`requires-python` follows the
  `python_version` question). The template files themselves are plain Jinja2 text.

## Run (local)

```bash
git clone https://github.com/louis-philippe-d/pipeline-template.git
cd pipeline-template
copier copy --defaults . ../my-pipeline   # generate a project with the default answers
cd ../my-pipeline
uv sync --extra dev                       # install runtime + dev dependencies
make check                                # lint + typecheck + unit tests
```

**No Docker.** No `Dockerfile`, compose file, or `.dockerignore` exists anywhere in the tree
(`git ls-files` and `git grep -i docker` both come up empty). There is no container workflow.

The clone → copy → sync → check chain was **not executed** on the documentation host (copier
absent, installs forbidden). What *was* verified: `copier.yml` parses as valid YAML, and the
whole template renders cleanly through Jinja2 with Copier's `_envops` settings and the
default answers — evidence in [Usage](#usage).

## Usage

### Generate a project

```bash
copier copy . my-new-project           # interactive: asks all 7 questions
copier copy --defaults . my-pipeline   # non-interactive: defaults only
```

**Unverified** (copier not installed). Simulated instead with Jinja2 using the default
answers and Copier's `_envops` delimiters: all 10 `template/` files rendered with 0 errors;
the rendered `pyproject.toml` parses as valid TOML (`name = "my_pipeline"`,
`version = "0.1.0"`, `requires-python = ">=3.10"`, script entry `my_pipeline =
my_pipeline.cli:main`); the 4 rendered `.py` files pass `py_compile`.

### Install the generated project

```bash
uv sync --extra dev        # or: pip install -e ".[dev]"
```

**Unverified** (installs forbidden). Runtime deps: `click`, `structlog`, `pyyaml`;
dev deps: `pytest`, `pytest-cov`, `ruff`, `mypy`, `pre-commit`, `types-PyYAML`.

### Makefile targets (from `template/Makefile.jinja`)

| Command | Does | Verified tonight |
| --- | --- | --- |
| `make install` | `uv sync --extra dev` | no |
| `make test` | `uv run pytest tests/unit/ -v` | no |
| `make test-integration` | `uv run pytest tests/integration/ -v -m integration` | no |
| `make test-all` | `uv run pytest tests/ -v` | no |
| `make lint` | `ruff check .` + `ruff format --check .` | no |
| `make lint-fix` | `ruff check --fix .` + `ruff format .` | no |
| `make typecheck` | `uv run mypy src/` | no |
| `make check` | lint + typecheck + test | no |
| `make clean` | remove build artifacts, `__pycache__`, `.pyc` | no |
| `make build` | `uv build` | no |
| `make publish` | `uv build` + `uv publish` | no |

None were run (pytest / ruff / mypy absent). Unverified caveat: the generated pytest config
sets `--strict-markers` but never registers the `integration` marker used by
`template/tests/integration/test_integration.py.jinja:10`, so `make test-integration` and
`make test-all` may fail at collection with an unknown-mark error.

### The generated CLI

```bash
my_pipeline --help
my_pipeline --version
my_pipeline process input.txt -o output.yaml
my_pipeline -c config.yaml process input.txt
```

`process` is a deliberate placeholder (TODO at `template/src/{{ package_name }}/cli.py.jinja:54`):
it logs start/finish and writes `{"status": "placeholder", "input": …}` as YAML. `-c` loads
a YAML config file (`log_level` key supported). **Unverified** (needs `structlog` +
`pyyaml` at runtime).

### `scripts/new-feature.sh` — verified

```bash
./scripts/new-feature.sh add-user-auth
```

Validates the feature name is lowercase kebab-case, refuses to run on a dirty worktree, then
creates branch `pipeline/<name>`. Actually run tonight (rendered copy in a scratch
directory):

- `bash -n` → exit 0 (syntax OK)
- no arguments → usage message, exit 1
- `Bad_Name` → "Error: Feature name must be lowercase kebab-case (a-z, 0-9, hyphens only)",
  exit 1
- `add-user-auth` in a clean empty git repository → "Created branch: pipeline/add-user-auth",
  exit 0; `git branch --show-current` → `pipeline/add-user-auth`

### Pipeline orchestration docs (generated project)

Generated projects ship `docs/README.md` describing the 5-role pipeline
(Planner / Executor / Reviewer / Reworker / Finisher), a commit-subject state machine
(`plan:`, `task-N:`, `review-task-N: PASS|FAIL`, `fix-task-N:`), and safety rules (clean
worktree before any role runs, never `git add .`, final test suite must pass before merge).
The generated `.gitignore` also ignores `docs/REVIEW.md`
(`template/.gitignore.jinja:144`) because the review file is overwritten each round.

## Configuration

`copier.yml` asks 7 questions (file validated as YAML; defaults and choices below):

| Question | Default | Choices | Used for |
| --- | --- | --- | --- |
| `project_name` | `my-pipeline` | — | generated README title, CLI help text |
| `description` | "A production-grade Python pipeline" | — | package docstring, README, CLI help |
| `package_name` | `my_pipeline` | — | import name, `src/` directory, script name |
| `author_name` | "Louis-Philippe Dubrule" | — | `pyproject.toml` authors |
| `author_email` | `louis-philippe@dubrule.ca` | — | `pyproject.toml` authors |
| `python_version` | `3.10` | 3.10 / 3.11 / 3.12 | `requires-python`, ruff target, mypy |
| `license` | `MIT` | MIT / Apache-2.0 / GPL-3.0 / Proprietary | pyproject license **text only** |

Note: the author defaults name one specific person — override them when generating a project
for anyone else. Template engine settings: `_templates_suffix: .jinja`, standard Jinja
delimiters, `keep_trailing_newline: true`.

## Project layout

```
pipeline-template/
├── copier.yml                                  # 7 questions + Copier settings
├── docs/
│   ├── 2026-07-25-PLAN-copier-template.md      # original 3-task build plan
│   └── REVIEW.md                               # task-3 review (verdict: PASS)
└── template/                                   # everything below is rendered into new projects
    ├── .gitignore.jinja                        # standard Python ignores + docs/REVIEW.md
    ├── Makefile.jinja                          # install / test / lint / typecheck / build / publish
    ├── README.md.jinja                         # the generated project's README
    ├── pyproject.toml.jinja                    # hatchling build; click/structlog/pyyaml; ruff + mypy config
    ├── docs/README.md.jinja                    # 5-role pipeline documentation
    ├── scripts/new-feature.sh.jinja            # branch helper (kebab-case + clean-tree checks)
    ├── src/{{ package_name }}/
    │   ├── __init__.py.jinja                   # __version__ = "0.1.0"
    │   └── cli.py.jinja                        # click CLI with placeholder `process` command
    └── tests/
        ├── unit/test_cli.py.jinja              # --version / --help / process placeholder tests
        └── integration/test_integration.py.jinja  # skipped placeholder
```

## CI / hooks

None — stated plainly:

- **No CI**: no `.github/workflows/`, `.gitlab-ci.yml`, or any other CI configuration is
  tracked (`git ls-files` grep for docker / compose / github / gitlab / workflow / hook /
  pre-commit → no matches).
- **No pre-commit hooks**: the plan's Task 2 promised
  `template/.pre-commit-config.yaml.jinja` (`docs/2026-07-25-PLAN-copier-template.md:45`)
  but it was never committed to any revision. Generated projects list `pre-commit>=3.0` as
  a dev dependency (`template/pyproject.toml.jinja:27`) but ship no hook configuration.
- **No git hooks**: `core.hooksPath` is unset and the repository's hooks directory contains
  only the stock `.sample` files.

## License

**None.** No `LICENSE` file is tracked (`git ls-files` → no match) and no SPDX identifiers
appear anywhere (`git grep -i SPDX` → empty). The `license` question only fills the
`license = { text = "…" }` metadata field of the generated `pyproject.toml` — no LICENSE
file is generated for new projects either.
