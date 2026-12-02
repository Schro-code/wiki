---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# IAM Identity Center (AWS SSO)

## What it is

**IAM Identity Center** (formerly AWS SSO) is the organisation-level directory and access list that sits **above the accounts**. It holds the workforce **users and groups** and the **assignments** that say who may use which role in which account.

## What problem it solves

Each [[aws-accounts|account]] has its own IAM, so a company with 50 accounts would need 50 copies of every employee. Identity Center keeps one user per person and one login for all accounts.

## Notes

```
AWS ORGANIZATION
  IAM IDENTITY CENTER   <- your user lives here (not in any account)
    users / groups (often synced from Entra ID)
    permission sets (templates of policies)
    assignments: user|group + permission set + account
  account A [roles, resources]   account B [roles, resources]   ...
```

- **Your Identity Center user is not an IAM identity.** It cannot call S3 or EC2 by itself. Its only power is to *ask for roles* you are assigned. It is above the accounts in structure, **not more powerful**: a staff card that opens nothing, it only lets you pick up your assigned uniforms.
- **Permission set** = template of policies (e.g. "power user: everything except IAM"). Closest Azure match: a **role definition**; an assignment ≈ an **Azure role assignment**.
- **Assignment → real role.** When a permission set is assigned to an account, Identity Center creates an IAM role **in that account only**, named `AWSReservedSSO_<permission-set>_<suffix>`: permissions copied from the template, **trust policy trusting Identity Center**, managed by Identity Center (account admins cannot edit it). One set assigned to 10 accounts = 10 roles.
- In the CLI config, `sso_role_name` is the **permission set name**; the real role has the longer `AWSReservedSSO_...` name.
- **Two durations, both set by admins (not on the laptop):**
  - Access portal session (the SSO token): default 8 h, configurable 15 min to 90 days.
  - Permission set session (the temporary keys): default 1 h, 1 to 12 h.
- If your login page redirects to Microsoft, Identity Center is using Entra ID as its identity source.
- Remove all your assignments: login still works (the token proves who you are), but getting keys fails ("No access").

## Relations

- [[iam-roles]] — what an assignment turns into inside each account
- [[aws-sso-login-flow]] — the full chain from login to a signed call
- [[aws-cli-profiles]] — how the CLI points at a permission set and account

## Tags

#aws
