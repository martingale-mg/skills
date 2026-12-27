---
name: mg-help
description: Displays a complete directory and usage guide for all user skills available in this environment, including descriptions, triggers, and how to invoke them. Use when the user asks for help with skills, a list of all skills, commands, aliases, or how to use their skills.
---
# All Skills Help

Provide a clear, structured English overview and usage guide for all user-created skills available in this environment.

## Summary

This skill serves strictly as a reference and help directory for the user's skills. It does not execute other skills' workflows; instead, it lists them with descriptions, triggers, and practical usage examples.

## When to Use

- The user asks for help with skills, a complete list of skills, or what commands exist.
- The user wants to know trigger aliases (for example `@snake`, `@notflix`, `@gem-git`, `@oprava`).
- The user asks how to invoke or combine their skills.

## Steps

1. Group the user skills logically so the user can scan them quickly:
   - Text formatting and case converters (`edit-text-*`)
   - Text editing, lists, voice prompts, and summaries
   - Translation and chat utilities (`tra-eng`, `tra-cze`, `rename-chat`, `note-taker`, `keep`)
   - Media and explanations (`notflix-card`, `notflix-epizody-seriálu`, `to-human`, `poopposter`)
   - Developer, Linux, and skill management (`browser-extension-developer`, `linux-terminal`, `agy-account-auth`, `skill-add`, `skill-edit`, `mg-help`)
   - GEM and GemBridge ecosystem (`gem`, `gem-help`, `gem-install`, `gem-install-help`, `gem-control`, `gem-audit`, `gem-telegram`, `gem-publish`, `gem-init`, `gem-git`, `gem-architekt`, `gem-help-telegram`)
2. For every skill, include:
   - Skill name (without internal prefixes)
   - Short English description of what it does
   - Trigger aliases / commands (`@...` or keyword)
   - One brief usage example
3. Add a short usage guide explaining:
   - How to trigger a skill directly with `@alias` followed by text or context.
   - How to ask for a filtered view (for example, only `gem` skills or only text case converters).
   - How to keep skills up to date using `skill-add` and `skill-edit`.

## User Skills Directory

### Text Case Converters

- `edit-text-snake-case` – Converts text to `snake_case` without changing words or numbers. Triggers: `@edit-text-snake-case`, `@snake-case`, `@snakecase`, `@podtrzitka`, `@snake`, `@mg`. Example: `@snake-case My File Name`
- `edit-text-screaming-snake-case` – Converts text to `SCREAMING_SNAKE_CASE`. Triggers: `@edit-text-screaming-snake-case`, `@screaming-snake`, `@macro-case`, `@konstanta`, `@upper-snake`, `@mg`. Example: `@konstanta max retry count`
- `edit-text-kebab-case` – Converts text to `kebab-case`. Triggers: `@edit-text-kebab-case`, `@kebab-case`, `@kebabcase`, `@pomlcky`, `@slug`, `@mg`. Example: `@slug Article About Linux`
- `edit-text-screaming-kebab-case` – Converts text to `SCREAMING-KEBAB-CASE`. Triggers: `@edit-text-screaming-kebab-case`, `@screaming-kebab`, `@upper-kebab`, `@caps-kebab`, `@pomlcky-caps`, `@mg`. Example: `@upper-kebab version one`
- `edit-text-camel-case` – Converts text to `camelCase`. Triggers: `@edit-text-camel-case`, `@camel-case`, `@camelcase`, `@lower-camel`, `@promenna`, `@mg`. Example: `@promenna user count`
- `edit-text-pascal-case` – Converts text to `PascalCase`. Triggers: `@edit-text-pascal-case`, `@pascal-case`, `@pascalcase`, `@upper-camel`, `@trida`, `@mg`. Example: `@trida window manager`
- `edit-text-lowercase` – Converts text to lowercase while preserving formatting. Triggers: `@edit-text-lowercase`, `@lowercase`, `@mala-pismena`, `@all-lower`, `@lower`, `@mg`. Example: `@lower TEXT`
- `edit-text-uppercase` – Converts text to UPPERCASE. Triggers: `@edit-text-uppercase`, `@uppercase`, `@all-caps`, `@velka-pismena`, `@caps`, `@mg`. Example: `@caps hello world`
- `edit-text-title-case` – Converts text to Title Case. Triggers: `@edit-text-title-case`, `@title-case`, `@titlecase`, `@nadpis`, `@titulky`, `@mg`. Example: `@nadpis kubuntu guide`
- `edit-text-sentence-case` – Converts text to sentence case. Triggers: `@edit-text-sentence-case`, `@sentence-case`, `@sentencecase`, `@vetny-format`, `@prvni-velke`, `@mg`. Example: `@vetny-format first sentence. second sentence.`
- `edit-text-alternating-case` – Converts text to alternating case. Triggers: `@edit-text-alternating-case`, `@alternating-case`, `@alt-case`, `@stridave`, `@spongebob`, `@mg`. Example: `@spongebob nice idea`
- `edit-text-case-converter` – Universal conversion between casing styles. Triggers: `@edit-text-case-converter`, `@case`, `@velka-mala`, `@format-textu`, `@casing`, `@mg`. Example: `@case convert to camelCase: my text`

### Text Editing, Lists, Prompts and Summaries

- `edit-text-remove-diacritics` – Strips diacritics from text. Triggers: `@edit-text-remove-diacritics`, `@bez-diakritiky`, `@ascii`, `@no-diacritics`, `@odstran-hacky`, `@mg`. Example: `@ascii Prilis zlutoucky kun`
- `edit-text-error-correction` – Fixes spelling, punctuation, diacritics, and `i`/`y` in Czech text. Triggers: `@edit-text-error-correction`, `@oprava`, `@pravopis`, `@korektura`, `@grammar`, `@mg`. Example: `@korektura meli jsme jit domu`
- `edit-text-bullet-list` – Converts text into a bulleted list. Triggers: `@edit-text-bullet-list`, `@bullets`, `@odrazky`, `@seznam`, `@bullet-list`, `@mg`. Example: `@odrazky milk, bread, butter`
- `edit-text-numbered-list` – Converts text into a numbered list. Triggers: `@edit-text-numbered-list`, `@numbered-list`, `@cislovany-seznam`, `@poradi`, `@steps`, `@mg`. Example: `@steps create branch, edit code, push`
- `edit-text-voice-prompt` – Polishes conversational transcript into a clean English AI prompt. Triggers: `@edit-text-voice-prompt`, `@voice-prompt`, `@prompt`, `@hlas-prompt`, `@agent-prompt`, `@mg`. Example: `@voice-prompt build a script that...`
- `edit-text-quicker` – Condenses text while preserving meaning. Triggers: `@edit-text-quicker`, `@quicker`, `@zkrat`, `@tl-dr`, `@strucne`, `@mg`. Example: `@tl-dr [long text]`

### Translation, Notes and Chat Utilities

- `tra-eng` – Translates text into natural English without filler. Triggers: `@tra-eng`, `@preloz-en`, `@do-anglictiny`, `@translate-en`, `@en`, `@mg`. Example: `@en We can start.`
- `tra-cze` – Translates text into natural Czech without filler. Triggers: `@tra-cze`, `@preloz-cz`, `@do-cestiny`, `@translate-cs`, `@cz`, `@mg`. Example: `@cz Ready to deploy.`
- `rename-chat` – Proposes 3 thread titles based on conversation content. Triggers: `@rename-chat`, `@prejmenuj-chat`, `@nazev-chatu`, `@chat-title`, `@rename`, `@mg`. Example: `@nazev-chatu`
- `note-taker` – Captures and edits voice notes in lowercase plain text. Triggers: `@note-taker`, `@hlasovka`, `@diktovani`, `@prepis`, `@voice-note`, `@mg`. Example: `@hlasovka call doctor tomorrow`
- `keep` – Formats text or response as a note and saves to Google Keep. Triggers: `@keep`, `@uloz-do-keepu`, `@poznamka`, `@keep-note`, `@save-keep`, `@mg`. Example: `@keep Save last response`

### Media, Explanations and Satire

- `notflix-card` – Builds an overview card for a movie, series, or audiobook. Triggers: `@notflix-card`, `@notflix`, `@karta`, `@film`, `@serial`, `@audiokniha`. Example: `@film Dune Part Two`
- `notflix-epizody-seriálu` – Lists seasons and episodes of a series with summaries. Triggers: `@notflix-epizody-seriálů`, `@notflix-epizody`, `@epizody`, `@serial-epizody`, `@seznam-dilu`. Example: `@epizody Severance`
- `to-human` – Explains code, logs, config, or DOM plainly without jargon. Triggers: `@to-human`, `@true-human`, `@lidsky`, `@vysvetli-kod`, `@preloz-kod`, `@mg`. Example: `@lidsky [terminal output]`
- `poopposter` – Cynical socio-political commentator and satirist. Triggers: `@poopposter`, `@satira`, `@glosa`, `@komentar`, `@shitpost`, `@mg`. Example: `@satira new decree`

### Developer, Linux and Skill Management

- `browser-extension-developer` – Scaffolds Chrome (MV3) and Firefox extensions as a bash command for Kubuntu. Triggers: `@browser-extension-developer`, `@extension`, `@addon`, `@chrome`, `@firefox`, `@manifest-v3`, `@mg`. Example: `@extension copy URL button`
- `linux-terminal` – Step-by-step Linux (especially Kubuntu) diagnostics and fixes. Triggers: `@linux-terminal`, `@terminal`, `@linux`, `@kubuntu`, `@bash`, `@diagnostika`, `@mg`. Example: `@linux audio broken after update`
- `agy-account-auth` – Switches and verifies Google accounts in Antigravity CLI via terminal. Triggers: `@agy-account-auth`, `@agy`, `@antigravity`, `@ucet`, `@auth`, `@login`, `@mg`. Example: `@agy switch account`
- `mg-help` – Complete directory and usage guide for all user skills. Triggers: `mg-help`, skills help. Example: `mg-help`
- `skill-add` – Installs or updates a user skill from a file or `SKILL.md`. Triggers: `@skill-add`, `@skill_add`, `@add-skill`, `@pridej-skill`, `@novy-skill`, `@import-skill`, `@mg`. Example: `@novy-skill [spec]`
- `skill-edit` – Edits existing user skills and auxiliary files. Triggers: `@skill-edit`, `@skill_edit`, `@edit-skill`, `@uprav-skill`, `@upravit-skill`, `@skill`, `@mg`. Example: `@edit-skill update rename-chat description`

### GEM and GemBridge Ecosystem

- `gem` – Core skill for terminal work, diagnostics, and Git workflows. Triggers: `gem` / terminal tasks. Example: `Check repository status via gem`
- `gem-help` – Lists and explains GEM, Git, GemBridge, and automation skills. Triggers: `gem-help`, `gem help`. Example: `gem-help`
- `gem-install` – Installs, verifies, troubleshoots, and uninstalls GemBridge (ports 8765/8766, extensions). Triggers: GemBridge install. Example: `Verify GemBridge install`
- `gem-install-help` – Quick guide to installing and running GemBridge on Linux and Windows. Triggers: GemBridge guide. Example: `How to start GemBridge for the first time?`
- `gem-control` – Controls GemBridge sessions, windows, loops, and workers. Triggers: GemBridge orchestration. Example: `Create a new session in GemBridge`
- `gem-audit` – Audits Git/GitHub status, README, and documentation. Triggers: repository audit. Example: `Check README and Git status`
- `gem-telegram` – Connects a Telegram bot via BotFather to GemBridge. Triggers: Telegram + GemBridge. Example: `Link Telegram bot to GemBridge`
- `gem-publish` – Checks release readiness and creates versioned archives. Triggers: publish / release. Example: `Prepare archive for new release`
- `gem-init` – Safe, read-only initialization of a new chat against a project. Triggers: chat/project init. Example: `Initialize repository context`
- `gem-git` – Manages Git and GitHub workflows, branches, PRs, issues, and tags. Triggers: `gem-git` / Git tasks. Example: `Create branch and commit changes`
- `gem-architekt` – Splits large tasks into self-contained parts and checks alignment. Triggers: architecture planning. Example: `Break this project into phases`
- `gem-help-telegram` – Reference guide for creating a Telegram bot and linking GemBridge. Triggers: Telegram + GemBridge help. Example: `How to connect Telegram to GemBridge?`

## Gotchas

- Always check whether a task needs a specialized action skill instead of this help skill.
- Keep output focused on the user's skills directory; do not expose internal system skill prefixes.
