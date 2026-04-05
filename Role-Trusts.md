# `role-trusts`

`role-trusts` is the indirect-control command for identity review.

Use it when direct RBAC does not fully explain who really controls a principal, an application, or
an access path.

## What This Command Answers

- Which ownership, federation, or app-trust relationships matter here?
- Which identity can influence another one even without an obvious direct RBAC path?
- Which trust edge deserves immediate follow-up?

## Run It

```bash
azurefox --outdir ./azurefox-demo role-trusts --output table
```

For deeper correlation:

```bash
azurefox --outdir ./azurefox-demo role-trusts --output json
```

## When To Use It

- when a principal looks important but raw RBAC does not explain why
- when app ownership or federated identity may be the real control path
- after [Permissions](Permissions) or [Privesc](Privesc) points to a principal that may be
  controlled indirectly

## What To Look For

- app ownership that could let one identity influence a stronger app or principal
- federated trust relationships that cross an important boundary
- trust edges pointing toward already-privileged principals
- relationships that are easier to validate or act on than a noisier set of metadata links

## Why It Matters

Not all real control shows up as a direct Azure role assignment.

In many environments, the deciding question is not just "who has access?" but "who can influence
the identity that has access?" `role-trusts` helps you see those indirect control paths before they
get buried under raw directory detail.

## What To Do Next

- Use [RBAC](RBAC) if you need to pair the trust edge with direct assignment evidence.
- Use [Auth Policies](Auth-Policies) if tenant-wide policy posture may make the trust edge easier
  to abuse.
- Escalate the interesting side of the trust edge into targeted follow-up instead of treating every
  app relationship as equally important.

## Boundary

`role-trusts` should surface meaningful trust edges that change control.

It is not a generic directory graph dump or a replacement for broader cross-tenant analysis.
