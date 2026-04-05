# Command Guides

These pages turn AzureFox command intent into operator-facing guidance.

They are written to answer four practical questions quickly:

- what the command is for
- when to run it
- what to look for in the output
- what to do next if the command finds something important

The current command-guide pass covers `core`, `identity`, and `secrets` because those sections
usually establish orientation, privilege context, and the first high-value secret paths earliest.

## Core Command Guides

- [inventory](Inventory)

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

## Secrets Command Guides

- [keyvault](Keyvault)
- [tokens-credentials](Tokens-Credentials)

## Recommended Reading Order

Start with:

1. [inventory](Inventory)
2. [whoami](Whoami)
3. [principals](Principals)
4. [permissions](Permissions)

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
- use [Keyvault](Keyvault) when secret-management boundaries look more important than general
  resource counts
- use [Tokens Credentials](Tokens-Credentials) when you need the shortest path to likely
  credential-bearing workloads

## Practical Pattern

For a fast identity pass:

```bash
azurefox --outdir ./azurefox-demo inventory --output table
azurefox --outdir ./azurefox-demo whoami --output table
azurefox --outdir ./azurefox-demo principals --output table
azurefox --outdir ./azurefox-demo permissions --output table
azurefox --outdir ./azurefox-demo privesc --output table
```

For a quick secrets-oriented follow-up:

```bash
azurefox --outdir ./azurefox-demo keyvault --output table
azurefox --outdir ./azurefox-demo tokens-credentials --output table
```

If you want broader grouped runs instead of individual commands:

```bash
azurefox --outdir ./azurefox-demo all-checks --section core --output table
azurefox --outdir ./azurefox-demo all-checks --section identity --output table
azurefox --outdir ./azurefox-demo all-checks --section secrets --output table
```

That gives you wider artifact packages, but the command guides below are still the best place to
understand what each command is actually telling you.
