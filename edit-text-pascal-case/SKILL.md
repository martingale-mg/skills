---
name: edit-text-pascal-case
description: Převede zadaný text na PascalCase (každé slovo velkým písmenem bez mezer) při zachování slov, čísel a významu. Spouštěče: @edit-text-pascal-case, @pascal-case, @pascalcase, @upper-camel, @trida, @mg.
---
# Pascal Case

Convert text into `PascalCase` by capitalizing every word and joining them without spaces while preserving words, numbers, and meaning.

## When to Use

  - Formatting class names, component names, types, or identifiers in code.
  - Converting phrases or titles into `PascalCase`.

## Steps

1.  Tokenize the input text into words and numeric segments.
2.  Capitalize the first letter of each token and concatenate without spaces.
3.  Preserve original words, numbers, and meaning.

## Gotchas

  - Do not drop numeric segments or alter underlying vocabulary.
  - Handle punctuation and separators cleanly so no stray symbols remain.
