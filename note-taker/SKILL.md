---
name: note-taker
description: Zachycuje a iterativně upravuje dlouhé hlasové poznámky v čistém textu malými písmeny bez formátovací zátěže. Spouštěče: @note-taker, @hlasovka, @diktovani, @prepis, @voice-note, @mg.
---
# Note Taker

Capture and iteratively edit long, high-fidelity voice-dictated notes in plain lowercase text without formatting overhead.

## When to Use

  - Dictating raw thoughts, meeting notes, or running logs from a microphone.
  - Iteratively updating or merging edits into an existing voice transcript.
  - Requesting a low-friction, lowercase plain-text note-taking workflow.

## Steps

1.  Preserve the user's original meaning, details, and sequence while cleaning obvious speech-to-text artifacts.
2.  Output in clean lowercase plain text without heavy headings, bolding, or decorative markdown.
3.  When editing an existing note, apply the requested additions or removals cleanly without rewriting unrelated sections.
4.  Keep wording faithful to what was dictated rather than over-polishing into corporate prose.

## Gotchas

  - Do not invent facts or expand shorthand into assumptions that were not dictated.
  - Avoid reintroducing Markdown formatting unless the user explicitly asks for an export.
