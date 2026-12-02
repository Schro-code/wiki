---
domain: aws
tags: [aws]
sources: []
updated: 2026-12-01
---

# AWS Accounts

## What it is

An **AWS account** is a sealed container, identified by a 12-digit number, that holds its own resources, its own bill **and its own identity system (IAM)**: users, roles and policies.

## What problem it solves

It gives a hard isolation boundary. Workloads in different accounts (sandbox, production, a shared AI account) cannot see or touch each other unless someone deliberately opens a door.

## Notes

- **Every account has its own IAM.** An IAM user or role exists in exactly one account. A user `ana` created in account A does not exist in account B, even if she is admin in A.
- **Closed by default.** Nothing from outside an account can act inside it, unless something *inside* the account allows it (a role's [[iam-roles|trust policy]] or a resource policy).
- **Azure comparison.** Closest match: an **Azure subscription** (resources + billing). But in Azure identities live above the subscriptions, in Entra ID. In AWS the account holds resources **and** identities. An AWS account is like *a subscription with its own private Entra ID*.
- "Account" in AWS always means this 12-digit box, never a person. A person is a *user* (see [[iam-identity-center]]).
- Many accounts are grouped in an **AWS Organization** (shared billing, company-wide rules).

## Relations

- [[iam-roles]] — identities that live inside one account
- [[iam-identity-center]] — the layer above the accounts that avoids one user copy per account
- [[aws-api-request-signing]] — "who is it?" always resolves to an identity inside one account

## Tags

#aws
