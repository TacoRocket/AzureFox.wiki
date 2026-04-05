# Post-Exposure Azure Triage

This workflow is the quickest way to turn AzureFox into a post-exposure triage pass after a
suspected credential, token, session, or platform exposure.

The goal is not to run every command at random. The goal is to collect one coherent artifact set,
confirm what scope you actually have, then move from exposed credential paths into privilege,
trust, and reachable workloads in a consistent order.

## What This Workflow Is For

Use this workflow when you need to answer questions like:

- what tenant and subscription am I really assessing?
- where are the clearest credential, token, or pipeline-backed exposure paths?
- how far could exposed access go?
- which reachable or identity-bearing workloads deserve follow-up first?

## Collect One Artifact Set First

Start by writing everything into one directory so the output stays together:

```bash
azurefox --outdir ./azurefox-ir whoami --output table
azurefox --outdir ./azurefox-ir inventory --output table
azurefox --outdir ./azurefox-ir all-checks --section identity --output table
azurefox --outdir ./azurefox-ir all-checks --section config --output table
azurefox --outdir ./azurefox-ir all-checks --section secrets --output table
azurefox --outdir ./azurefox-ir all-checks --section resource --output table
azurefox --outdir ./azurefox-ir all-checks --section compute --output table
azurefox --outdir ./azurefox-ir all-checks --section network --output table
```

If Azure DevOps is in scope, add a resource pass for it with an explicit organization target:

```bash
AZUREFOX_DEVOPS_ORG=<org-name> azurefox --outdir ./azurefox-ir devops --output table
```

## Work The Triage In This Order

## 1. Confirm Scope First

Start with [Whoami](Whoami) and [Inventory](Inventory).

This anchors the tenant, subscription, principal, and visible resource footprint before you draw
stronger conclusions from any other command output.

Focus on:

- the current tenant and subscription context
- whether your session is broader or narrower than expected
- the service families dense enough to matter first

## 2. Find Exposed Credential And Change Paths

Next, focus on:

- [Env-Vars](Env-Vars)
- [Tokens-Credentials](Tokens-Credentials)
- [Keyvault](Keyvault)
- [Arm-Deployments](Arm-Deployments)
- [Devops](Devops)

This is the fastest layer for answering:

- where plain-text settings or credential-bearing runtime paths may exist
- where Key Vault-backed configuration is in play
- where recent deployment history explains the current state
- where a named pipeline may still be able to reintroduce changes

Treat [Arm-Deployments](Arm-Deployments) and [Devops](Devops) as the change-path pair. One shows
what changed in Azure. The other shows whether a named upstream pipeline may still be able to do it
again.

## 3. Measure How Far Access Can Go

Then move into:

- [Permissions](Permissions)
- [Privesc](Privesc)
- [Managed-Identities](Managed-Identities)
- [Role-Trusts](Role-Trusts)
- [Auth-Policies](Auth-Policies)

This is the "if access was exposed, how far could it travel?" layer.

Focus on:

- which visible principals already have meaningful Azure control
- whether escalation paths are direct, indirect, or workload-backed
- whether managed identities change the real control picture
- whether tenant-wide auth posture makes a foothold more dangerous than it first appears

## 4. Prioritize Reachable And High-Consequence Workloads

Once scope, credentials, and privilege paths are clearer, move into:

- [Workloads](Workloads)
- [Endpoints](Endpoints)
- [Network-Effective](Network-Effective)
- [Network-Ports](Network-Ports)
- [App-Services](App-Services)
- [Functions](Functions)
- [API-Mgmt](API-Mgmt)
- [VMs](VMs)
- [VMSS](VMSS)
- [AKS](AKS)

This is where AzureFox helps you answer:

- which reachable workloads deserve follow-up first
- which exposed assets also carry Azure identity or operational consequence
- which ingress paths belong to the most important workloads instead of the noisiest ones

Start with the joined views, then drop into the service-specific page that matches the workload
family that rose to the top.

## 5. Pull In Platform-Specific Blast-Radius Surfaces

Finally, use these when the environment depends on them:

- [Automation](Automation)
- [ACR](ACR)
- [Storage](Storage)
- [Resource-Trusts](Resource-Trusts)
- [Databases](Databases)

These pages help when the blast radius depends more on execution hubs, supply paths, storage
boundaries, public-versus-private trust posture, or central data platforms than on one workload
alone.

## Short Version

If you need the one-line mental model:

Start with identity and inventory, pivot to secrets and pipeline exposure, then trace privilege,
trust, and reachable workloads.

## Practical Notes

- Keep one `--outdir` per investigation so the artifacts stay coherent.
- Use section runs first, then pivot into individual commands when one service family stands out.
- Treat [Whoami](Whoami) as mandatory. Most bad triage starts with assuming the wrong scope.
- If Azure DevOps matters, remember that [Devops](Devops) needs an explicit organization target.

## Where To Go Next

- Use [Command Guides](Command-Guides) when one phase surfaces a command you need to interpret more
  deeply.
- Use [Understanding Output](Understanding-Output) if you want a quick refresher on where artifacts
  land and how AzureFox organizes them.
