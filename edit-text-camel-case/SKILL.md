---
name: edit-text-camel-case
description: Převede zadaný text na camelCase (první slovo malé, další velkým písmenem bez mezer) při zachování slov, čísel a významu. Spouštěče: @edit-text-camel-case, @camel-case, @camelcase, @lower-camel, @promenna, @mg.
---
# Camel Case

Convert text into `camelCase` with a lowercase first word and capitalized subsequent words without spaces while preserving words, numbers, and meaning.

## When to Use

  - Formatting variable names, keys, properties, or function identifiers.
  - Converting phrases or snake/kebab strings into `camelCase`.

## Steps

1.  Tokenize the input text into words and numeric segments.
2.  Lowercase the first token and capitalize subsequent tokens, then join without spaces.
3.  Preserve original words, numbers, and meaning.

## Gotchas

  - Do not alter wording or drop numeric tokens.
  - Keep leading/trailing formatting clean without extra commentary.
