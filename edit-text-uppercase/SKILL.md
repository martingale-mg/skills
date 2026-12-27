---
name: edit-text-uppercase
description: PŘEVÁDÍ ZADANÝ TEXT NA VELKÁ PÍSMENA (ALL CAPS) BEZ JAKÉKOLI ZMĚNY SLOV, ČÍSEL, DIAKRITIKY, INTERPUNKCIE NEBO VÝZNAMU A ZACHOVÁVÁ PŮVODNÍ ZALOMENÍ ŘÁDKŮ. Spouštěče: @edit-text-uppercase, @uppercase, @all-caps, @velka-pismena, @caps, @mg.
---
# Uppercase Text

Convert user-provided text to ALL CAPS while preserving words, numbers, diacritics, punctuation, meaning, and original line breaks.

## When to Use

  - Formatting emphasis headers, warnings, labels, or shout-case lines in uppercase.
  - Converting Czech or multilingual text to uppercase without losing diacritics.

## Steps

1.  Convert all letters to uppercase including accented characters.
2.  Preserve original words, numbers, punctuation, meaning, and line breaks.
3.  Return the uppercased text cleanly.

## Gotchas

  - Do not strip diacritics or collapse blank lines.
  - Avoid adding commentary around the output.
