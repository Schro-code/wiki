---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# AWS SSO Login Flow: Token vs Keys

## What it is

The chain from `aws sso login` to an allowed or denied API call: one **SSO token** (who you are) is exchanged on demand for **temporary keys** (one account + one role), which sign every request.

## What problem it solves

One browser login gives access to many accounts and roles, with no long-lived keys on the laptop and automatic refresh of the short-lived ones.

## Notes

```
LOGIN (once, browser)
  you --> Identity Center: "I'm <user>"           --> SSO TOKEN (hours)
FIRST COMMAND with a profile
  CLI --> Identity Center: token + "account X, permission set Y"
          Identity Center checks your assignment
          role in X trusts Identity Center        --> TEMP KEYS (~1 h, cached)
EVERY CALL
  CLI signs with keys --> AWS: signature? who? policy? --> allow / deny
KEYS EXPIRE, token valid  --> CLI repeats the exchange silently
TOKEN EXPIRES             --> log in again
```

- **The token has no account and no role.** The role is chosen at **keys time**: that is what the profile tells the CLI.
- **One token, many key sets.** Each set = one account + one role. Using two profiles in the same hour = two cached sets.
- The token *is* sent, but only to Identity Center (`GetRoleCredentials`). Services like S3 only see signatures made with the keys. Keys are **issued in exchange** for the token, not derived from it.
- **Two caches on the laptop:**

```
~/.aws/sso/cache/  -> SSO token  (hours, from the login)
~/.aws/cli/cache/  -> temp keys  (shorter, refreshed with the token)
```

- **Copied files.** Both are bearer credentials: they work on any machine. Copied keys = one role, one account, until they expire. Copied token = keys for **every** role in **every** assigned account until the portal session ends. Protect `~/.aws/sso/cache/` like a password.
- `aws sts get-caller-identity` asks "who are these keys?". The answer is a role session, never Identity Center (it only hands out the uniform):
  `arn:aws:sts::<account>:assumed-role/AWSReservedSSO_<set>_<suffix>/<session-name>`
- **ARN** = AWS's unique name for anything: `arn:aws:<service>:<region>:<account-id>:<resource>`.
- The session length cannot be extended from the laptop; it is the admins' Identity Center setting. Automation can only re-run the login (browser approval still needed).

## Relations

- [[iam-identity-center]] — issues the token and the keys
- [[aws-credentials]] — what the temporary keys are
- [[aws-cli-profiles]] — how the CLI knows which account and role to ask for
- [[aws-access-troubleshooting]] — which link of this chain failed

## Tags

#aws
