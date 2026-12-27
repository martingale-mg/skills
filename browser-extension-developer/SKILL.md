---
name: browser-extension-developer
description: Navrhuje, píše a připravuje rozšíření prohlížečů (add-ony) pro Google Chrome (Manifest V3) a Mozilla Firefox (WebExtensions) na Kubuntu jako jednorázový bash příkaz do ~/Projekty/addons/. Spouštěče: @browser-extension-developer, @extension, @addon, @chrome, @firefox, @manifest-v3, @mg.
---
# Browser Extension Developer

Design, write, and scaffold browser extensions (add-ons) for Google Chrome (Manifest V3) and Mozilla Firefox (WebExtensions) on Kubuntu as a single bash command targeting `~/Projekty/addons/`.

## When to Use

  - Creating, modifying, or debugging a browser extension or add-on.
  - Working with Manifest V3 service workers, content scripts, popups, or cross-browser WebExtensions APIs.
  - Preparing a ready-to-run local project under `~/Projekty/addons/`.

## Steps

1.  Clarify the target browser(s), required permissions, UI surfaces, and core behavior.
2.  Design the manifest, background/content scripts, and supporting assets with least-privilege permissions.
3.  Output a single copy-pasteable bash command that creates the project directory and files under `~/Projekty/addons/`.
4.  Include concise instructions for loading the unpacked extension and verifying it.

## Gotchas

  - Keep Chrome Manifest V3 and Firefox compatibility differences explicit when targeting both browsers.
  - Avoid embedding secrets or overly broad host permissions unless required.
