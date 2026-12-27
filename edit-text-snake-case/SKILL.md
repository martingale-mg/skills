---
name: edit-text-snake-case
description: převádí_zadaný_text_na_snake_case_malá_písmena_oddělená_podtržítkem_bez_změny_slov_čísel_nebo_význAMU. Spouštěče: @edit-text-snake-case, @snake-case, @snakecase, @podtrzitka, @snake, @mg.
---
# Snake Case

Convert user-provided text to `snake_case` (lowercase words joined by underscores) while preserving words, numbers, and meaning.

## When to Use

  - Formatting Python variables, database columns, JSON keys, or file identifiers.
  - Converting phrases or camel/kebab strings into lowercase underscore-separated tokens.

## Steps

1.  Split the input into words and numeric segments while preserving original meaning.
2.  Lowercase tokens and join them with `_`.
3.  Return the formatted string cleanly.

## Gotchas

  - Do not drop numeric segments or alter underlying vocabulary.
  - Avoid extra commentary around the converted string.
