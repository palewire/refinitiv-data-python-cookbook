# Agent Guide

This repository is the source for the LSEG Data Python Cookbook, a tutorial
site that teaches people to use the LSEG Data Library for Python. It is built
with Sphinx and MyST and published to Amazon S3. It does not define a Python
package; the only Python code is the docs configuration, a script that writes
the login config, and small development helpers in `scripts/`.

## Repository Structure

- `docs/src/`: The tutorial pages (Markdown), the Sphinx `conf.py`, and images.
- `docs/createconf.py`: Writes `lseg-data.config.json` from secrets in the environment.
- `scripts/`: Worktree and suppression-check helpers.
- `tests/`: Tests for the helpers in `scripts/` and the agent skills.
- `.github/workflows/`: Checks and the documentation deploy.
- `Makefile`: Common development commands.

## Teaching content comes first

Students follow these pages and type the code. Do not rewrite tutorial text,
code samples, or the commands the pages teach unless the user asks. Ruff and
other tools do not run on the Markdown pages. Do not add notebooks or format
them.

## Deploys

A push to `main` runs `.github/workflows/continuous-deployment.yaml`, which
builds the site with real LSEG credentials from repository secrets and uploads
it to a public S3 bucket. Never merge, dispatch, or change that workflow
without explicit approval from a person. Never read, print, or commit
`.env` files, `lseg-data.config.json`, or credentials.

## Development Workflow

```sh
make bootstrap   # install locked dependencies (primary checkout or worktree)
make check       # fast, non-mutating lint, format, type, workflow checks
make verify      # check, tests, and a docs build
```

`make docs-check` builds the docs with code cells turned off
(`nb_execution_mode=off`), because running them needs a real LSEG login. It
checks the page structure, links between pages and the theme, not the code
output. CI runs the full build with secrets.

Use `make fix` or `make format` only when changes to source files are
intended. `make hooks` may also modify files.

### Lint and type suppressions

`make check` includes `make suppression-check`. It lists every `# noqa`,
`# ty: ignore[...]` and `# type: ignore` comment in the Python files and
compares the list with `scripts/suppression_baseline.json`. It fails when a
suppression is new, or when the baseline lists one that is gone. Never add a
suppression just to make a check pass. Fix the code first. If one is truly
needed, name the rule and write the reason after it, for example
`# noqa: S603 - fixed argument list`. To update the baseline, run
`uv run python scripts/check_suppression_inventory.py --write-baseline` (add
`--allow-growth` only with a reviewer's agreement).

### Agent skills

Skills live in `.github/skills/<name>/SKILL.md`. Run `make link-skills` (also
part of `make bootstrap`) so Claude Code finds them. `tests/test_skills.py`
checks the layout.

## Worktrees and Parallel Agents

Start new work from the remote copy of `main`. Fetch first, branch from
`origin/main`, then set up the worktree:

```sh
git fetch origin main
git worktree add -b my-branch ../my-repo-my-branch origin/main
cd ../my-repo-my-branch
make bootstrap
```

- Never branch from local `main`.
- Edit only the current checkout. Give each agent its own worktree.
- Do not run `git stash`, `git reset`, `git clean`, or `git checkout -- .` in a
  checkout another session may use. Make a temporary WIP commit instead.
- Never hand-edit generated files.
- After a pull request merges, remove its worktree and branch.
  `make prune-worktrees` lists what is safe to remove.

## Change Guidelines

- Write Google-style docstrings for every Python function, including private
  ones: list every argument and what is returned or raised, and add an
  `Examples` section when it makes sense.
- Use short type hints (`list`, `X | None`).
- Add tests under `tests/` when logic in `scripts/` changes.
- Do not commit generated build output, virtual environments, `.env` files, or
  credentials.
