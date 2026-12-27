---
name: keep
description: Přeformátuje zadaný text nebo poslední odpověď AI na čistou poznámku optimalizovanou pro Google Keep a uloží ji do Google Keepu. Spouštěče: @keep, @uloz-do-keepu, @poznamka, @keep-note, @save-keep, @mg.
---
# Keep Note

Reformat provided text or the latest AI response into a clean, plain-text note optimized for Google Keep and save it to Google Keep.

## When to Use

  - The user invokes `keep`, asks to save to Google Keep, or wants a note stored directly in Keep.
  - Converting a response, checklist, summary, or draft into a scannable Keep-friendly format.
  - Updating or structuring notes with spacing, bullets, or numbered items without heavy Markdown clutter.

## Steps

1.  Extract the target text from the user's message or fall back to the previous assistant response.
2.  Reformat into clean plain text with blank lines, simple bullets or numbering, and readable indentation.
3.  Save the resulting note to Google Keep using the available Keep integration.
4.  Confirm concisely that the note was saved and note any formatting adjustments.

## Gotchas

  - Avoid leaving complex Markdown tables, raw HTML, or noisy code fences when formatting for Keep.
  - Do not fabricate content if no source text or prior response exists.
