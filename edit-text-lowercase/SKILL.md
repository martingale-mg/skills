---
name: edit-text-lowercase
description: převádí zadaný text na malá písmena (vše malým) bez jakékoli změny slov, čísel, diakritiky, interpunkce nebo významu a zachovává původní zalomení řádků. Spouštěče: @edit-text-lowercase, @lowercase, @mala-pismena, @all-lower, @lower, @mg.
---
# Lowercase Text

Convert user-provided text to lowercase while preserving words, numbers, diacritics, punctuation, meaning, and original line breaks.

## When to Use

  - Normalizing uppercase or mixed-case text into lowercase without losing accents or structure.
  - Preparing plain-text notes or labels in lowercase.

## Steps

1.  Convert all letters to lowercase including accented characters.
2.  Preserve original words, numbers, punctuation, meaning, and line breaks.
3.  Return the lowercased text cleanly.

## Gotchas

  - Do not strip diacritics or collapse blank lines.
  - Avoid adding commentary around the output.
