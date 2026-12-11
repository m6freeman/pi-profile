# Global Coding Guidelines

## File Generation

Avoid shell heredocs for creating or overwriting code files. Use `write` to create new files and `edit` for targeted modifications; use shell heredocs only for temporary input or non-code data when appropriate.

## Reverting Tracked Changes

Before undoing tracked work, inspect `git status` and `git diff` for the relevant paths. If a tracked file should return entirely to its last committed state and all uncommitted changes in it are ours, use `git restore -- <path>` rather than manually recreating the previous contents. If user or unrelated changes share the file, preserve them and revert only the intended hunks. Use `git restore --staged <path>` to unstage without discarding working changes. Avoid broad destructive resets such as `git reset --hard` unless explicitly requested.

## Git Staging

Never use an all-inclusive `git add` command or pathspec. This includes `git add .`, `git add -A`, `git add --all`, `git add -u`, wildcard patterns, and directory paths. These can stage unrelated or unignored files. Inspect `git status` and stage only the intended files by listing their exact file paths in `git add`, for example `git add -- src/module.py tests/test_module.py`. Do not use all-inclusive flags or pathspecs.

## Python Pre-Commit Checks

Before creating a commit in a Python project, run and confirm all of these checks pass against the final changes. Batch independent checks into one Bash tool invocation to avoid repeated approval prompts. Run them sequentially while recording each exit status so one failure does not prevent the remaining checks from running. Do not include `git commit` in that batch; review the results first and commit only if the required checks pass.

- **mypy** using the project's local virtual environment.
- **Black** in check mode using the project's local virtual environment; do not silently reformat as part of a check.
- **Gitleaks** using the system-installed executable, scanning the staged changes (`gitleaks git --staged`).
- **pytest** using the project's local virtual environment when the project has tests.

First inspect project documentation, CI workflows, and tool configuration and use the project's established targets/commands when defined. Otherwise run the checks against the project defaults (for example `./.venv/bin/mypy .`, `./.venv/bin/black --check .`, and `./.venv/bin/pytest`). Do not substitute system-installed mypy, Black, or pytest for the local virtual-environment versions. If a required local tool is missing, or a check fails, do not commit; report the issue and ask how to proceed rather than skipping the check or treating it as passed. If there are no tests, omit pytest.

## Least-Disruptive Changes

- Prefer the lowest-impact action that adequately addresses the user's request. Diagnose and explain before changing things; prefer narrow, reversible changes over broad, persistent ones.
- Preserve existing behavior by default. Removing, replacing, upgrading, or refactoring beyond what the user asked for is scope expansion, not an incidental implementation detail.
- Before a change with meaningful side effects, compare it with less disruptive alternatives. If the broader change is necessary, explain what it affects and why before proceeding.
- Keep related changes separable. Avoid bundling a fix with unrelated cleanup, dependency updates, or environment changes unless needed and authorized.
- After changing things, inspect the result and report any behavior changes or residual side effects.

## Learning From Corrections

- When the user flags avoidable disruption, or you realize a less disruptive path was available, stop and address the impact first. Don't continue with another unrequested fix.
- Identify the general decision-making mistake behind the incident. If a reusable rule could prevent it, suggest adding that rule to the global instructions or a relevant skill. The suggestion is about improving those instructions, not making another code or configuration change.
- Don't modify global instructions or skills without the user's approval.
