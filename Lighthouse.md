# `lighthouse`

`lighthouse` shows Azure Lighthouse delegated management in the current scope.

Use it when you need to know whether another tenant already has management authority over the
subscription or resource groups you are reviewing.

## What This Command Answers

- Is Azure Lighthouse present here?
- Which outside tenant has delegated management authority?
- Which delegation changes the control picture most?

## Run It

```bash
azurefox --outdir ./azurefox-demo lighthouse --output table
```

For saved structured review:

```bash
azurefox --outdir ./azurefox-demo lighthouse --output json
```

## When To Use It

- when the environment may be managed by a service provider or another tenant
- when local RBAC does not fully explain who can operate in the subscription
- when cross-tenant management authority could matter more than local principal inventory

## What To Look For

- subscription-scope delegation before narrower scopes
- strong delegated roles
- standing access that matters immediately
- managed-by tenant context that changes who really controls operations here

## Why It Matters

Azure Lighthouse changes the trust boundary.

A subscription may look locally understandable while still being materially controlled by identities
from another tenant. `lighthouse` makes that delegated-management story visible early enough that
you do not misread the real administrative picture.

## What Should Stand Out First

- subscription-scope delegations before resource-group-scope delegations
- strong delegated roles near the top
- standing access before lighter or eligible-only posture
- unusual or failed state cues that deserve validation

## If You See..., Go Next To...

- If you see subscription-scope delegation with `has_owner_role=true` or
  `has_user_access_administrator=true`, go next to [Permissions](Permissions) because it helps you
  compare that delegated management path against the strongest local Azure control paths.
- If you see a narrower resource-group delegation that still looks important, go next to [RBAC](RBAC)
  because it helps separate the delegated scope from the local tenant's direct assignment evidence.

## What To Do Next

- Treat broad strong delegations as priority review items.
- Pair this output with [Permissions](Permissions) and [RBAC](RBAC) if you need to compare local
  and delegated control.
- If an outside tenant has meaningful standing access, include that trust boundary in the rest of
  your identity assessment.

## Boundary

`lighthouse` is a delegated-management triage command.

It should show where outside-tenant management already exists. It is not a full tenant-to-tenant
explorer or a workflow for changing delegated access.
