---
name: edit-text-screaming-kebab-case
description: PŘEVÁDÍ-ZADANÝ-TEXT-NA-SCREAMING-KEBAB-CASE-VELKÁ-PÍSMENA-ODDĚLENÁ-POMLČKOU-BEZ-ZMĚNY-SLOV-ČÍSEL-NEBO-VÝZNAMU. Spouštěče: @edit-text-screaming-kebab-case, @screaming-kebab, @upper-kebab, @caps-kebab, @pomlcky-caps, @mg.
---
# Screaming Kebab Case

Convert user-provided text to `SCREAMING-KEBAB-CASE` (uppercase words joined by hyphens) while preserving words, numbers, and meaning.

## When to Use

  - Formatting uppercase hyphen-delimited labels, tags, or identifiers.
  - Converting phrases or snake/camel strings into uppercase hyphenated tokens.

## Steps

1.  Split the input into words and numeric segments while preserving original meaning.
2.  Convert tokens to uppercase and join them with `-`.
3.  Return the formatted string cleanly.

## Gotchas

  - Do not drop numeric segments or alter underlying vocabulary.
  - Avoid extra commentary around the converted string.
