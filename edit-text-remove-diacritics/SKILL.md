---
name: edit-text-remove-diacritics
description: Odstraní diakritiku (háčky, čárky a kroužky) ze zadaného textu při zachování původního znění, interpunkce, čísel a odřádkování. Spouštěče: @edit-text-remove-diacritics, @bez-diakritiky, @ascii, @no-diacritics, @odstran-hacky, @mg.
---
# Remove Diacritics

Strip diacritical marks from text while preserving original wording, punctuation, numbers, and line breaks.

## When to Use

  - Preparing Czech or accented text for legacy systems, filenames, URLs, or SMS/ASCII constraints.
  - Removing hooks, acute accents, and rings without altering sentence structure.

## Steps

1.  Remove diacritics from accented characters cleanly.
2.  Preserve original wording, casing, punctuation, numbers, and line breaks.
3.  Return the ASCII-friendly text without extra commentary.

## Gotchas

  - Do not paraphrase, translate, or reformat whitespace during stripping.
  - Verify special characters like `ß` or ligatures are handled sensibly.
