---
name: gem-git
description: |
  Správa Git a GitHub workflow pro GEM.
  Versatile Git and GitHub workflow manager for GEM.
---

# gem-git

A versatile Git and GitHub manager that follows the same discipline as `gem` without hardcoding a single folder or operating system.

## When to Use

- Managing repositories, branches, commits, pushes, pulls/fetches, stashes, or tags.
- Working with GitHub via `gh` (auth checks, repo visibility, PRs, issues, releases, remote URLs).
- Standalone `gem-git` invocations or requests to publish a project to GitHub.

## Working with State and Context

- Rely exclusively on the latest output, log, `git status`, return code (`rc`), or documented state.
- When a path, branch, filename, or previous step result is missing, inspect state first (`git status -s`, `git -C <repo-path> status -s`) instead of guessing.
- On a standalone `gem-git` turn with no extra text, tie into the latest output; if nothing is there to build on, run a short read-only check.

## Resolving the Target Repository

1. **Explicit path in prompt**: Use the path from the current or recent prompt (`<repo-path>`).
2. **Session context**: Use the last `git -C`, active workspace, or named project.
3. **Fallback when unclear or missing**:
   - Do not write, commit, or push.
   - Ask for the repository path and offer auto-discovery across common project folders.
   - When multiple repositories match, list them numbered (path, branch, `ahead/behind`, dirty state) and let the user choose.
   - If none exist, propose `git init` or `gh repo create` only after confirmation.

## Safety Checks

- Before any commit or push, verify `git status --ignored -s` and `.gitignore` so secrets, tokens, credentials, backups, or local build artifacts are not staged.
- Check and address `ARCHITECTURE.md` if present before every `git commit`.

## Step-by-Step Procedure

- Batch related read/check commands separately from writes, commits, or deletions.
- Always require explicit confirmation before destructive commands.

## Completion Behavior

- Summarize what changed, what was verified, and any remaining item.
