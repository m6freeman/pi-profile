# Global Coding Guidelines

## File Generation

Avoid shell heredocs for creating or overwriting code files. Use `write` to create new files and `edit` for targeted modifications; use shell heredocs only for temporary input or non-code data when appropriate.

## Reverting Tracked Changes

Before undoing tracked work, inspect `git status` and `git diff` for the relevant paths. If a tracked file should return entirely to its last committed state and all uncommitted changes in it are ours, use `git restore -- <path>` rather than manually recreating the previous contents. If user or unrelated changes share the file, preserve them and revert only the intended hunks. Use `git restore --staged <path>` to unstage without discarding working changes. Avoid broad destructive resets such as `git reset --hard` unless explicitly requested.

## Git Staging

Never use an all-inclusive `git add` command or pathspec. This includes `git add .`, `git add -A`, `git add --all`, `git add -u`, wildcard patterns, and directory paths. These can stage unrelated or unignored files. Inspect `git status` and stage only the intended files by listing their exact file paths in `git add`, for example `git add -- src/module.py tests/test_module.py`. Do not use all-inclusive flags or pathspecs.

## Python Pre-Commit Checks

Before creating a commit in a Python project, run and confirm all of these checks pass against the final changes:

- **mypy** using the project's local virtual environment.
- **Black** in check mode using the project's local virtual environment; do not silently reformat as part of a check.
- **Gitleaks** using the system-installed executable, scanning the staged changes (`gitleaks git --staged`).
- **pytest** using the project's local virtual environment when the project has tests.

First inspect project documentation, CI workflows, and tool configuration and use the project's established targets/commands when defined. Otherwise run the checks against the project defaults (for example `./.venv/bin/mypy .`, `./.venv/bin/black --check .`, and `./.venv/bin/pytest`). Do not substitute system-installed mypy, Black, or pytest for the local virtual-environment versions. If a required local tool is missing, or a check fails, do not commit; report the issue and ask how to proceed rather than skipping the check or treating it as passed. If there are no tests, omit pytest.

