---
name: gem-audit
description: Checks Git and GitHub repository status, audits Markdown files and documentation in context and repository, removes or updates outdated docs, and aligns README and architecture documentation. Use when inspecting repo state, syncing docs, or verifying Git/GitHub status.
---

# repo-docs-git-audit

Inspect Git and GitHub repository status and align documentation (primarily README and architecture docs) with the actual state of the project.

## When to Use

- Checking status of all local Git repositories, branches, uncommitted changes, and remote GitHub state.
- Auditing Markdown files and docs starting from the current context, or discovering additional `.md` files in the repository.
- Updating or removing outdated documentation and unifying `README` and architecture descriptions.

## Steps

1. Map context and Markdown files:
   - First locate Markdown files and documents referenced or loaded in the current context.
   - If none exist in context, search for `.md` files and documentation folders in the repository.
2. Check Git and GitHub:
   - Verify repository state (branches, uncommitted changes, conflicts, `origin` state, tags/releases, and GitHub sync).
   - If multiple Git repositories or candidates exist, list them and clarify ambiguities before destructive actions.
3. Evaluate and update documentation:
   - Compare existing docs against actual code, structure, and Git history.
   - Update `README` and architecture documentation in particular; propose or remove outdated or duplicate Markdown files after verifying boundaries.
4. Verify and report:
   - Summarize documentation changes, deleted or modified files, and current Git/GitHub state.
   - On errors, report exact status and propose one concrete fix.

## Gotchas

- Always verify safety boundaries and user confirmation before deleting files or rewriting history.
- Keep documentation changes grounded in verified repository state, not assumptions.
