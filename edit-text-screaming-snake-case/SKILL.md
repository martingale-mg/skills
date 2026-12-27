---
name: edit-text-screaming-snake-case
description: PŘEVÁDÍ_ZADANÝ_TEXT_NA_SCREAMING_SNAKE_CASE_VELKÁ_PÍSMENA_ODDĚLENÁ_PODTRŽÍTKEM_BEZ_ZMĚNY_SLOV_ČÍSEL_NEBO_VÝZNAMU. Spouštěče: @edit-text-screaming-snake-case, @screaming-snake, @macro-case, @konstanta, @upper-snake, @mg.
---
# Screaming Snake Case

Convert user-provided text to `SCREAMING_SNAKE_CASE` (uppercase words joined by underscores) while preserving words, numbers, and meaning.

## When to Use

  - Formatting environment variables, constants, or macro identifiers.
  - Converting phrases or snake/camel strings into uppercase underscore-separated tokens.

## Steps

1.  Split the input into words and numeric segments while preserving original meaning.
2.  Convert tokens to uppercase and join them with `_`.
3.  Return the formatted identifier cleanly.

## Gotchas

  - Do not drop numeric segments or alter underlying vocabulary.
  - Avoid extra commentary around the converted string.
