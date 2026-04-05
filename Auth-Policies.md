# `auth-policies`

`auth-policies` gives tenant-level identity policy context.

Use it when you need to understand whether guest access, app registration, consent, or related
tenant controls make later identity findings more dangerous than they first appear.

## What This Command Answers

- Does the tenant look permissive or restrictive?
- Are guest entry, app creation, or consent-driven growth easier than they should be?
- Which tenant-wide rules change how you should interpret later identity findings?

## Run It

```bash
azurefox --outdir ./azurefox-demo auth-policies --output table
```

For a saved artifact:

```bash
azurefox --outdir ./azurefox-demo auth-policies --output json
```

## When To Use It

- early in identity review when tenant-wide policy posture matters
- after a suspicious trust or app path appears
- when you need to know whether a small foothold could grow because policy is too permissive

## What To Look For

- broad guest or external access posture
- permissive app-registration settings
- consent posture that makes app-based access easier to land or extend
- plain-language findings that explain impact without forcing you to decode policy names

## Why It Matters

Tenant-wide policy settings change the meaning of many later findings.

An environment with loose guest controls, broad app creation, or permissive consent may turn a
small identity foothold into a much larger problem. `auth-policies` helps you interpret the rest of
the identity surface in the right policy context.

## What To Do Next

- Use [Role Trusts](Role-Trusts) if permissive posture makes ownership or federation more
  important.
- Use [Permissions](Permissions) if the policy posture makes a specific principal especially
  concerning.
- Treat weak tenant controls as context that raises the urgency of related identity findings.

## Boundary

`auth-policies` is a tenant-control context command.

It should explain which policy settings change identity risk. It is not a full Entra audit or a
per-user sign-in review.
