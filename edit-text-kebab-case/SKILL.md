---
name: edit-text-kebab-case
description: převádí-zadaný-text-na-kebab-case-malá-písmena-oddělená-pomlčkou-bez-změny-slov-čísel-nebo-významu. Spouštěče: @edit-text-kebab-case, @kebab-case, @kebabcase, @pomlcky, @slug, @mg.
---
# Kebab Case

Convert user-provided text to `kebab-case` (lowercase words joined by hyphens) while preserving words, numbers, and meaning.

## When to Use

  - Formatting URL slugs, CSS classes, file names, or hyphen-separated tags.
  - Converting phrases or camel/snake strings into lowercase hyphenated tokens.

## Steps

1.  Split the input into words and numeric segments while preserving original meaning.
2.  Lowercase tokens and join them with `-`.
3.  Return the formatted string cleanly.

## Gotchas

  - Do not drop numeric segments or alter underlying vocabulary.
  - Avoid extra commentary around the converted string.
