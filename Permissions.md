# `permissions`

`permissions` is the fast triage command for powerful Azure identities.

Use it when you want to know which visible principals should be reviewed first because they hold
the most operationally important RBAC access.

## What This Command Answers

- Which principals have the strongest visible Azure roles?
- Which ones have the broadest scope?
- Which identities combine strong roles with repeated privilege signals?

## Run It

```bash
azurefox --outdir ./azurefox-demo permissions --output table
```

For a saved artifact you can sort or correlate later:

```bash
azurefox --outdir ./azurefox-demo permissions --output json
```

## When To Use It

- after [Principals](Principals) gives you the visible identity inventory
- when the environment has too many assignments to rank manually
- when you need the shortest path to the principals that matter most first

## What To Look For

- `Owner`, `User Access Administrator`, and other high-impact roles
- subscription-level or otherwise broad scopes
- principals with multiple strong assignments
- the current identity if it is also highly privileged

## Why It Matters

In most environments, only a small number of principals can significantly change the control story.

`permissions` puts those identities near the top so you do not have to read every RBAC row to
discover which service principal, user, or managed identity could actually take over or reshape the
environment.

## What To Do Next

- Use [RBAC](RBAC) to inspect the underlying role and scope evidence.
- Use [Privesc](Privesc) when a privileged principal may also create a likely escalation path.
- Use [Managed Identities](Managed-Identities) if the powerful principal is workload-linked.

## Boundary

`permissions` is a principal-first triage command.

It should identify the powerful principals quickly. It is not meant to replace raw assignment
evidence or model every effective permission in Azure.
