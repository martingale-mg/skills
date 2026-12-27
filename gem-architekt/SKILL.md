---
name: gem-architekt
description: |
  Rozkládá velké úkoly na jasné, samostatné části.
  Helps break down large tasks into clear, self-contained parts.
---

# Gem Architect

Help turn a large request into a clear plan and then into standalone assignments for subsequent work passes.

## When to Use

- Breaking a large task into smaller, complete parts.
- Preparing initialization prompts without prior conversation history.
- Isolating parallel work branches.
- Verifying that results respect the original scope and constraints.

## Steps

1. Clean up the prompt, preserve key facts and acronyms, and resolve only ambiguities that change the outcome.
2. Record goal, inputs, constraints, expected outputs, and completion criteria separately.
3. Split work into cohesive parts rather than overly fine-grained single operations.
4. Label each part with a fixed numbered heading and list its inputs, boundaries, expected output, and verification method.
5. Before delivery, verify that parts cover the original goal, stay within constraints, and can be handed off independently.

## Output

Return a concise plan:

- original goal,
- active constraints,
- numbered work parts,
- completion criteria,
- any open questions.
