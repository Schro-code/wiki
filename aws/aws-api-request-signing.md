---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# AWS API Requests: Signed and Checked One by One

## What it is

**Every action in AWS is an API call over HTTPS**: CLI, console clicks, SDKs, Terraform, Claude Code calling Bedrock. Each call is **signed** with a secret key and **checked on its own**: signature → who is it → do the policies allow it.

## What problem it solves

AWS must know who sent each of millions of requests per second, without sending passwords over the wire and without servers having to remember logged-in users.

## Notes

- **Three possible designs:** send the password every time (stolen once, stolen forever); server-side sessions (every server must share memory, fragile); **prove you know a secret without sending it** (a signature). AWS uses the third (Signature Version 4).
- A request carries the **access key ID** (public, like a username), the **signature** and, for temporary keys, a **session token**. **The secret key is never sent.**
- **Stateless.** No "logged in" state on the API side. Each request is evaluated from scratch:

```
request --> [signature OK?] --> [who is it?] --> [policies allow?] --> yes/no
```

- **Policies are evaluated live.** If an admin removes a permission at 10:05, a call at 10:06 fails even with keys valid until 11:00 (a few seconds of propagation). Valid keys prove *who* you are; they don't freeze *what* you can do.
- **Default deny.** If no policy allows an action, it is refused.
- **Bearer consequence.** Whoever holds valid keys (or a valid SSO token) *is* you. AWS does not check which machine they are on.

## Relations

- [[aws-credentials]] — the keys used to sign
- [[iam-roles]] — the "who" most requests resolve to
- [[aws-access-troubleshooting]] — which step of this check failed

## Tags

#aws
