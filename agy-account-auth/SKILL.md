---
name: agy-account-auth
description: Přepínání, odhlašování a ověřování Google účtů v Antigravity CLI (agy) přes terminál bez automatického otevírání prohlížeče, včetně extrakce jednorázového ověřovacího odkazu. Spouštěče: @agy-account-auth, @agy, @antigravity, @ucet, @auth, @login, @mg.
---
# Antigravity Account Auth

Guide account switching, sign-out, and Google account verification in Antigravity CLI (`agy`) via the terminal without automatic browser launch, including extracting the one-time verification URL when `Account verification is required` occurs.

## When to Use

  - Signing in to, switching, or signing out of accounts in `agy`.
  - Resolving account verification errors in Antigravity CLI.
  - Diagnosing accounts that fail to report quotas or limits.

## Steps

1.  Inspect the current account and session state in `agy`.
2.  Sign out or switch the target account as needed and extract the verification URL.
3.  Complete verification and confirm that quotas load properly.
