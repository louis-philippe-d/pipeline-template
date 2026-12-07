# AGENTS.md — pipeline-template

## What this is
Copier template scaffolding production-grade Python pipeline projects
(click CLI + structlog + pyyaml, pytest unit/integration, ruff, strict
mypy, Makefile, 5-role agent-pipeline docs). 13 files, 8 commits, all
from 2026-07-25 (HEAD 942546d). No root README before 2026-12-04; one
was written then.

## Environment
- copier is NOT installed here; real `copier copy` is unverified. Use a
  jinja2 render of template/ with copier.yml defaults + _envops as the
  smoke check (10/10 files render, pyproject parses as TOML, sources
  py_compile, script passes bash -n).
- /usr/bin/python3 has PyYAML for copier.yml validation; the agent
  python has jinja2 + tomllib but no yaml/pytest/structlog.
- Generated projects need Python 3.10–3.12 and uv.

## Commands
- Generate: `copier copy --defaults . <dst>` (unverified on this host).
- Render smoke check: jinja2 render of template/ with defaults, then
  py_compile the 4 .py outputs and bash -n scripts/new-feature.sh.
- scripts/new-feature.sh enforces kebab-case + clean worktree; run it
  only from a clean tree (it creates `pipeline/<name>`).

## Conventions
- The product is copier.yml + the 10 .jinja files under template/;
  docs/ is frozen build history (plan + review) — don't regenerate it.
- Question defaults hardcode one author (Louis-Philippe Dubrule /
  louis-philippe@dubrule.ca) — override on generation for other owners.
- Commit subjects drive the pipeline state machine (plan: / task-N: /
  review-task-N:) — keep that convention if the pipeline is resumed.

## Gotchas
- Plan promised template/.pre-commit-config.yaml.jinja (plan:45) and
  template/docs/ACTIVE_PLAN (plan:23,65) — neither ever existed in any
  commit; don't assume hooks or an ACTIVE_PLAN file are configured.
- Generated pytest uses --strict-markers but never registers the
  `integration` marker (test_integration.py.jinja:10) — make
  test-integration / make test-all likely error at collection
  (unverified: pytest unavailable).
- Generated .gitignore ignores docs/REVIEW.md (overwritten each round
  by design — don't "fix" it).
- No CI, no hooks, no Docker, no LICENSE anywhere in this repo.

## Docs to keep in sync
README.md (root, new 2026-12-04); template/README.md.jinja and
template/docs/README.md.jinja (these ship into every generated project
— change them here, never in generated repos); docs/2026-07-25-PLAN…md
and docs/REVIEW.md are frozen history.
