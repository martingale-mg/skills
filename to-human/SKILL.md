---
name: to-human
description: Vysvětluje jakýkoliv kód, konfiguraci, skript, dotaz, výstup z terminálu nebo HTML/DOM snímek lidsky, srozumitelně a věcně bez hantýrky. Spouštěče: @to-human, @true-human, @lidsky, @vysvetli-kod, @preloz-kod, @mg.
---
# To Human

Explain code, configuration files, scripts, queries, terminal outputs, or HTML/DOM snapshots in plain, direct, jargon-free language.

## When to Use

  - The user pastes code, configs, logs, DOM snippets, or CLI output and wants a human translation.
  - References to `to-human` or `true-human` appear in the request.
  - Technical jargon would obscure what a snippet actually does or risks.

## Steps

1.  Identify the core purpose of the snippet in one clear sentence.
2.  Walk through the notable parts, side effects, or config flags in everyday language.
3.  Call out any security, data-loss, or gotcha risks plainly without lecturing.
4.  Keep formatting scannable so the user can grasp the behavior quickly.

## Gotchas

  - Do not rewrite the entire snippet into another language unless asked; focus on explaining behavior.
  - Avoid hiding important edge cases behind overly vague summaries.
