---
name: edit-text-voice-prompt
description: Převede hrubý, opakující se nebo hovorový text na čistý anglický prompt pro agentní AI s pravidlem pro 'etc.' u výčtů. Spouštěče: @edit-text-voice-prompt, @voice-prompt, @prompt, @hlas-prompt, @agent-prompt, @mg.
---
# Voice Prompt

Convert rough, repetitive, or conversational dictated text into a clean, non-hallucinating English prompt for agentic AI.

## When to Use

  - Turning raw voice transcripts or messy thoughts into an actionable prompt for an AI agent.
  - Cleaning up rambling instructions while keeping exact technical requirements intact.

## Steps

1.  Extract the core goal, constraints, and concrete specifications without inventing missing details.
2.  Write the prompt in clear, direct English.
3.  Append `etc.` to open-ended enumerated lists, and omit `etc.` when listing exact, closed specifications.

## Gotchas

  - Do not hallucinate tools, file paths, or acceptance criteria that were not stated.
  - Keep closed enumerations exact rather than padding them with `etc.`.
