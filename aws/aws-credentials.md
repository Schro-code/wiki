---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# AWS Credentials: Long-lived vs Temporary Keys

## What it is

AWS keys come in exactly two kinds: **long-lived keys** (belong to an IAM user, never expire) and **temporary keys** (belong to a role session, expire automatically).

## What problem it solves

Since whoever holds the keys *is* you ([[aws-api-request-signing]]), a leaked key is dangerous. Temporary keys turn a leak into a short window instead of a permanent hole.

## Notes

| | Long-lived | Temporary |
|---|---|---|
| Parts | access key ID + secret | access key ID + secret + **session token** |
| ID prefix | `AKIA...` | `ASIA...` |
| Belongs to | IAM user (or root) | a **role session** |
| Expires | never, until deleted/disabled | automatically (minutes to hours) |
| Issued by | created once, by hand | **STS** (Security Token Service), on demand |

- Both kinds sign requests the same way.
- Most real breaches start with long-lived keys pushed to GitHub. A leaked `ASIA` key from 3 days ago is already dead; an `AKIA` key still works.
- Modern practice (and SSO setups): **no long-lived keys at all**, only temporary ones.
- **Keys vs SSO token.** Temporary keys = one role in one account, ~1 h. The SSO token is not a key: it can *mint* new keys for every assigned role (see [[aws-sso-login-flow]]). A leaked token is worse.

## Relations

- [[iam-roles]] — temporary keys are a session of a role
- [[aws-sso-login-flow]] — how the CLI gets and refreshes temporary keys

## Tags

#aws
