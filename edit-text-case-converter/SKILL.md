---
name: edit-text-case-converter
description: Převádí zadaný text mezi všemi styly velikosti písmen při zachování slov, čísel a interpunkce. Spouštěče: @edit-text-case-converter, @case, @velka-mala, @format-textu, @casing, @mg.
---
# Case Converter

Convert text across casing styles while preserving words, numbers, and punctuation.

## When to Use

  - Switching text between sentence case, title case, camelCase, snake_case, kebab-case, or uppercase/lowercase.
  - Standardizing identifiers or headings without changing underlying content.

## Steps

1.  Identify the requested target casing style from the user's prompt.
2.  Transform letter casing consistently across words and tokens.
3.  Keep numbers, diacritics, and punctuation intact.

## Gotchas

  - Do not alter wording or drop characters during conversion.
  - Handle acronyms and compound tokens carefully when the target style is ambiguous.
