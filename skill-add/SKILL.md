---
name: skill-add
description: Instalace nebo aktualizace agentních skillů v rozhraní Gemini z připojených souborů, markdown návrhů nebo vložené specifikace SKILL.md. Spouštěče: @skill-add, @skill_add, @add-skill, @pridej-skill, @novy-skill, @import-skill, @mg.
---
# Skill Add

Install or update agent skills in the Gemini interface from attached files, markdown drafts, or an inline `SKILL.md` specification.

## When to Use

  - Adding a new skill from a file, attachment, or draft specification.
  - Importing or updating a `SKILL.md` definition including auxiliary files.
  - Packaging single-file or multi-file skills with proper YAML frontmatter.

## Steps

1.  Verify the `name`, `description`, and `SKILL.md` structure before saving.
2.  Check for duplicate names and confirm whether the user wants to overwrite or rename.
3.  Ensure no unsupported remote execution or credentialed actions are embedded.
4.  Save the skill and concisely confirm what was created or updated.
