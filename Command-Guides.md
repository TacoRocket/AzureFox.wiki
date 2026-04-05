# Command Guides

These pages turn AzureFox command intent into operator-facing guidance.

They are written to answer four practical questions quickly:

- what the command is for
- when to run it
- what to look for in the output
- what to do next if the command finds something important

The first command-guide pass focuses on the `identity` section because that is where AzureFox
usually establishes context, privilege, trust, and escalation story earliest.

## Identity Command Guides

- [whoami](Whoami)
- [rbac](RBAC)
- [principals](Principals)
- [permissions](Permissions)
- [privesc](Privesc)
- [role-trusts](Role-Trusts)
- [lighthouse](Lighthouse)
- [auth-policies](Auth-Policies)
- [managed-identities](Managed-Identities)

## Recommended Reading Order

Start with:

1. [whoami](Whoami)
2. [principals](Principals)
3. [permissions](Permissions)

Then pivot based on what you learn:

- use [RBAC](RBAC) when you need the underlying assignment evidence
- use [Privesc](Privesc) when you want the most credible escalation paths first
- use [Role Trusts](Role-Trusts) when indirect control matters more than direct RBAC
- use [Auth Policies](Auth-Policies) when tenant-wide identity posture may change how risky a
  finding really is
- use [Managed Identities](Managed-Identities) when workload-linked Azure identities look more
  important than human accounts
- use [Lighthouse](Lighthouse) when outside-tenant delegated management may change the real control
  picture

## Practical Pattern

For a fast identity pass:

```bash
azurefox --outdir ./azurefox-demo whoami --output table
azurefox --outdir ./azurefox-demo principals --output table
azurefox --outdir ./azurefox-demo permissions --output table
azurefox --outdir ./azurefox-demo privesc --output table
```

If you want a broader grouped run instead of individual commands:

```bash
azurefox --outdir ./azurefox-demo all-checks --section identity --output table
```

That gives you a wider package of identity artifacts, but the command guides below are still the
best place to understand what each command is actually telling you.
