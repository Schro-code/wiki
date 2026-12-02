---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# IAM Roles

## What it is

An **IAM role** is an **identity** inside one account that has **no password and no long-lived keys**. You **assume** it temporarily and receive temporary keys; calls signed with them act *as the role*.

An **identity** is a "who" that AWS recognises in a request and checks policies for. IAM has two kinds: **users** (one specific person/app, own long-lived keys) and **roles** (no owner, worn temporarily).

## What problem it solves

It lets many people or services get permissions **temporarily**, without sharing passwords or creating long-lived keys, and it is the controlled door into a sealed [[aws-accounts|account]].

## Notes

- **Warning for Azure users.** An Azure role (e.g. Contributor) is a *list of permissions* assigned to a user. An AWS role is an *identity* you become. The Azure role definition is closer to an AWS policy or an Identity Center permission set.
- **Analogy:** a shared uniform in a locker. Authorised people put it on; doors open according to the uniform, not the person.
- **Two policies per role:**

| Policy | Question | Analogy |
|---|---|---|
| Trust policy | *Who* may assume this role? | The list taped to the locker |
| Permissions policy | *What* can the wearer do? | Which doors the uniform opens |

- Assuming is itself an API call (`sts:AssumeRole`), checked like any other:

```
caller --> STS: "keys for role X"
  1. signature OK?          -> who is asking
  2. trust policy of X      -> is the caller on the list?
  3. yes -> temporary keys (ASIA...) for a session of X
each later call -> permissions policy of X decides
```

- Trust policy listing you + empty permissions policy: assuming works, every action is then denied (default deny).
- Many sessions of the same role can exist at once; each has its own keys and a **session name** (usually your username/email), so logs still show *who* wore the uniform.
- **Cross-account:** keys from account A never work in account B. With A's keys you call `AssumeRole` on a role in B whose trust policy allows A, and get **new keys for B**.

## Relations

- [[aws-accounts]] — a role exists in exactly one account
- [[aws-credentials]] — what assuming a role returns
- [[iam-identity-center]] — creates roles in each account from permission sets

## Tags

#aws
