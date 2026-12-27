---
name: gem-publish
description: >-
  Vyhledá projekt, ověří připravenost vydání, vytvoří a zkontroluje verzované
  archivní soubory a případně připraví nahrání do cloudového úložiště.
  Použij při požadavku na publikaci, archivaci nebo kontrolu release readiness.
---

# gem-publish

Prepare and publish a clean, versioned release archive with thorough scanning, explicit ambiguity checks, and batched terminal execution.

## When to Use

- Creating a clean versioned archive for sharing or cloud upload.
- Checking repository version, tag, or commit before packaging.
- Building an archive excluding secrets, tokens, credentials, runtime state, and local build artifacts.

## Steps

1. **Locate and confirm the project folder**: Run one batched read-only check for candidate project directories (`<repo-path>`) and ask one confirmation question before packaging.
2. **Scan release readiness**: Inspect structure, `git status`, uncommitted changes, hardcoded local paths, and version (latest tag/release or short commit hash).
3. **Build and verify the versioned archive**: Stage only required files into a temporary folder outside the repo, exclude secrets/tokens/backups/build artifacts, optionally apply a configured archive passphrase (`<archive-passphrase>` - never bake a real secret into public skill docs), and verify listing/integrity.
4. **Upload and remind on sharing**: Upload only after scan and verification pass; remind to set read-only link sharing, share any passphrase separately from the link, and include setup notes for the target client.
5. **Resolve errors systematically**: Report exact error and `rc`, propose one batched fix, and re-verify.

## Gotchas

- Always batch discovery, scanning, packaging, and verification.
- Never include secrets, tokens, credentials, runtime folders, or local build artifacts in public archives.
- Legacy ZIP password protection is only a light barrier, not strong encryption; treat it as convenience gating, not a vault.
