---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# AWS Access Troubleshooting: Find the Broken Link

## What it is

A way to diagnose AWS access errors by asking **which link of the [[aws-sso-login-flow|login chain]] failed**, instead of memorising messages.

## What problem it solves

Access errors look alike and people often log in again for everything. Logging in only fixes the token link; most other failures need a different fix.

## Notes

```
LINK            WHAT BREAKS                   TYPICAL MESSAGE (keywords)
--------------  ----------------------------  ------------------------------
0 local config  profile missing / wrong file  "profile ... could not be found"
1 token         login expired                 "Token has expired",
                                              "Error loading SSO Token"
2 exchange      no assignment for that        "No access", "ForbiddenException"
                account + role
3 keys          keys expired and can't be     "ExpiredToken"
                refreshed (pasted by hand)
4 policy        in fine, role doesn't allow   "AccessDenied ... not authorized
                the action                     to perform <action>"
```

- Links 0 to 3 are about **getting in**; link 4 is about **what the role allows**. Logging in again never fixes link 4: switch to a role that allows it, or ask for the permission.
- The AccessDenied message names the role session (`assumed-role/AWSReservedSSO_...`) and the action (`iam:CreateRole`): it tells you who you are and what was missing.
- Link 0 example: `AWS_CONFIG_FILE` points to a managed file that lacks your personal profile. Nothing reached AWS.
- Something "disappeared"? Check the account (`aws sts get-caller-identity`) and the region before suspecting permissions.

## Relations

- [[aws-sso-login-flow]] — the chain these links belong to
- [[aws-api-request-signing]] — link 4 is the "policies allow?" step
- [[aws-cli-profiles]] — link 0

## Tags

#aws
