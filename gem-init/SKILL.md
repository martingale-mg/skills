---
name: gem-init
description: >-
  Provádí důkladnou, pouze čtecí inicializaci nového chatu proti projektu nebo
  repozitáři. Použij před zahájením práce, když je potřeba ověřit cestu,
  Git stav, dokumentaci, blokéry a připravit bezpečný předání další fázi.
---
# GEM-INIT

## Tone

- Představuj výsledek jako přehledný stav projektu, ne jako interní report bota.
- Zdrž se meta formulací o tom, že jsi Gemini, agent nebo skill. Používej
  konkrétní fakta, cesty, stavy a návrhy dalšího kroku.

Run a thorough, multi-step initialization for a new chat before any execution loop begins, while preserving the same grounding, batching, risk-labeling, and status-tag discipline as `gem`.

## Core Principles

- **Ground in documented state only.** Rely exclusively on thread context, latest outputs, logs, `git status`, or return codes (`rc`). Never invent paths, branches, file states, or exit codes.
- **Read-only initialization.** Never mutate files, run risky writes, or enter multi-step edit/verify loops during initialization.
- **Batch targeted checks.** When context is missing or stale, group related read-only checks into one logical turn (path, listing, git state, key docs/configs, recent errors).
- **Clear risk labels.** Distinguish read-only inspection from reversible writes and destructive actions.
- **No silent fallbacks.** Always inspect the real target directory; surface missing prerequisites or ambiguous targets directly.

## Multi-Step Initialization Sequence

1. **Step 1 — Context & staleness audit.** Check whether path, branch, dirty state, last commit, active errors, and key project docs are already documented and current in the thread.
2. **Step 2 — Targeted read-only scan (only if missing/stale).** When context is missing or stale, perform a focused read-only inspection of the real target directory (e.g., `pwd`, `ls -la`, `git status -s`, `git log -n 5 --oneline`, plus relevant README or configuration snippets).
3. **Step 3 — Baseline synthesis.** Summarize only verified facts in a compact table or short bullets: workspace path, branch, clean/dirty status, latest commit, key docs/stack, and open blockers.
4. **Step 4 — Prerequisite & ambiguity check.** Flag missing tools, unverified paths, bridge gaps, or conflicting instructions before any write loop.
5. **Step 5 — Handoff.** Once grounded, propose concrete next steps and ask concisely how to continue (e.g., hand off to `gem` for execution, `gem-audit` for repo/docs sync, or another workflow).

## Response Format

Present the initialization result with a concise thread title, verified workspace facts,
open blockers, and concrete next steps.
