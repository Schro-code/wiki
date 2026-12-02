---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# AWS CLI Profiles and SSO Sessions

## What it is

A **profile** is a local, named bookmark in the CLI config: *which login, which account, which role, which default region*. An **sso-session** block is the shared login settings that several profiles reuse.

## What problem it solves

You work with several account/role combinations. A profile saves typing them every time, and the sso-session lets one login cover all profiles that point to it.

## Notes

```ini
[sso-session corp]
sso_start_url = https://<company>.awsapps.com/start
sso_region = <region of Identity Center>
sso_registration_scopes = sso:account:access   # enables token refresh

[profile sandbox]
sso_session = corp
sso_account_id = <12 digits>
sso_role_name = <permission set name>
region = eu-west-1                              # default only, --region overrides
```

- **AWS never sees the profile.** It only tells the CLI what to ask Identity Center for. The profile does not hold permissions; it points to a role, and the role holds them.
- One account can have several profiles, one per role (e.g. power-user and admin on the same sandbox).
- `aws sso login --sso-session corp` logs in once for every profile with `sso_session = corp`.
- Pick a profile with `--profile name` or `AWS_PROFILE`. Without either, the CLI uses `default`.
- **`AWS_CONFIG_FILE` replaces `~/.aws/config`.** Managed setups (e.g. Claude Code via company policy) can point it to another file; then profiles that only exist in `~/.aws/config` are "not found". Check `env | grep AWS` first.

## Relations

- [[aws-sso-login-flow]] — what the CLI does with a profile
- [[iam-identity-center]] — where `sso_role_name` (the permission set) comes from

## Tags

#aws
