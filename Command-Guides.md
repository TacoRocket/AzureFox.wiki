# Command Guides

These pages turn AzureFox command intent into operator-facing guidance.

They are written to answer four practical questions quickly:

- what the command is for
- when to run it
- what to look for in the output
- what to do next if the command finds something important

The current command-guide pass covers `core`, `identity`, `config`, `secrets`, and `storage`
because those sections usually establish orientation, privilege context, configuration shape, and
the first high-value data and secret paths earliest.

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

## Config Command Guides

- [arm-deployments](Arm-Deployments)
- [env-vars](Env-Vars)

## Secrets Command Guides

- [keyvault](Keyvault)
- [tokens-credentials](Tokens-Credentials)

## Storage Command Guides

- [storage](Storage)

## Planned Buckets

These category buckets are reserved now so the wiki can scale without constant sidebar reshuffling:

- `resource`: `acr`, `api-mgmt`, `databases`, `resource-trusts`
- `network`: `nics`, `dns`, `endpoints`, `network-effective`, `network-ports`
- `compute`: `workloads`, `app-services`, `functions`, `aks`, `vms`, `vmss`, `snapshots-disks`
- orchestration: `all-checks`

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
- use [ARM Deployments](Arm-Deployments) when recent infrastructure changes explain the current
  environment better than static inventory alone
- use [Env Vars](Env-Vars) when workload configuration may reveal the next trust, secret, or
  dependency path
- use [Keyvault](Keyvault) when secret-management boundaries look more important than general
  resource counts
- use [Tokens Credentials](Tokens-Credentials) when you need the shortest path to likely
  credential-bearing workloads
- use [Storage](Storage) when exposed or weakly protected data stores may matter more than workload
  posture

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

For configuration and data-surface follow-up:

```bash
azurefox --outdir ./azurefox-demo arm-deployments --output table
azurefox --outdir ./azurefox-demo env-vars --output table
azurefox --outdir ./azurefox-demo storage --output table
```

If you want broader grouped runs instead of individual commands:

```bash
azurefox --outdir ./azurefox-demo all-checks --section core --output table
azurefox --outdir ./azurefox-demo all-checks --section identity --output table
azurefox --outdir ./azurefox-demo all-checks --section config --output table
azurefox --outdir ./azurefox-demo all-checks --section secrets --output table
azurefox --outdir ./azurefox-demo all-checks --section storage --output table
```

That gives you wider artifact packages, but the command guides below are still the best place to
understand what each command is actually telling you.
