# AzureFox Wiki

AzureFox is a Python CLI for offensive-focused Azure situational awareness.
This wiki is the operator guide layer: quick starts, walkthroughs, examples, and interpretation
help.

Repo docs remain the source of truth for versioned behavior, output contracts, and roadmap
decisions.

## Start Here

- [Getting Started](Getting-Started)
- [Platform Notes](Platform-Notes)
- [Running Against The Proof Lab](Running-Against-The-Proof-Lab)
- [Understanding Output](Understanding-Output)
- [Command Guides](Command-Guides)

## Command Guide Coverage

Current command-guide coverage in the wiki:

- Core: [Inventory](Inventory)
- Identity: [Whoami](Whoami), [Principals](Principals), [Permissions](Permissions), [RBAC](RBAC),
  [Privesc](Privesc), [Role-Trusts](Role-Trusts), [Cross-Tenant](Cross-Tenant), [Lighthouse](Lighthouse),
  [Auth-Policies](Auth-Policies), [Managed-Identities](Managed-Identities)
- Config: [Arm-Deployments](Arm-Deployments), [Env-Vars](Env-Vars)
- Secrets: [Keyvault](Keyvault), [Tokens-Credentials](Tokens-Credentials)
- Storage: [Storage](Storage)
- Resource: [Automation](Automation), [Devops](Devops), [ACR](ACR), [API-Mgmt](API-Mgmt),
  [Databases](Databases), [Resource-Trusts](Resource-Trusts)
- Network: [DNS](DNS), [Endpoints](Endpoints), [Application-Gateway](Application-Gateway), [Network-Effective](Network-Effective),
  [Network-Ports](Network-Ports), [Nics](Nics)
- Compute: [Workloads](Workloads), [App-Services](App-Services), [Functions](Functions),
  [AKS](AKS), [VMs](VMs), [VMSS](VMSS), [Snapshots-Disks](Snapshots-Disks)
- Orchestration: [Chains](Chains), [chains credential-path](Chains-Credential-Path), [All-Checks](All-Checks)

If you are new to AzureFox, start with [Command Guides](Command-Guides), then follow the reading
order from `inventory` into identity, config, secrets, storage, resource, network, compute, and
orchestration as the environment dictates.

## Common First Runs

Install AzureFox:

```bash
pip install azurefox
```

Run a quick identity sanity check:

```bash
azurefox --outdir ./azurefox-demo whoami --output table
```

Run a fast environment-shape check:

```bash
azurefox --outdir ./azurefox-demo inventory --output table
```

Run a broader grouped sweep:

```bash
azurefox --outdir ./azurefox-demo all-checks --output table
```

Run one section when you want a narrower grouped pass:

```bash
azurefox --outdir ./azurefox-demo all-checks --section identity --output table
```

Run targeted follow-up when configuration, secrets, or data paths matter most:

```bash
azurefox --outdir ./azurefox-demo arm-deployments --output table
azurefox --outdir ./azurefox-demo env-vars --output table
azurefox --outdir ./azurefox-demo keyvault --output table
azurefox --outdir ./azurefox-demo tokens-credentials --output table
azurefox --outdir ./azurefox-demo storage --output table
```

Run resource and network follow-up when the interesting path is a named deployment surface, service
boundary, or ingress path:

```bash
azurefox --outdir ./azurefox-demo automation --output table
AZUREFOX_DEVOPS_ORG=<org-name> azurefox --outdir ./azurefox-demo devops --output table
azurefox --outdir ./azurefox-demo endpoints --output table
azurefox --outdir ./azurefox-demo application-gateway --output table
azurefox --outdir ./azurefox-demo network-effective --output table
```

Run compute follow-up when the important question is which workload, cluster, host, or offline disk
path matters first:

```bash
azurefox --outdir ./azurefox-demo workloads --output table
azurefox --outdir ./azurefox-demo app-services --output table
azurefox --outdir ./azurefox-demo functions --output table
azurefox --outdir ./azurefox-demo aks --output table
azurefox --outdir ./azurefox-demo vms --output table
```

Run orchestration follow-up when you want either a targeted grouped path or a broad transitional
sweep:

```bash
azurefox --outdir ./azurefox-demo chains credential-path --output table
azurefox --outdir ./azurefox-demo all-checks --section identity --output table
```

The examples use portable relative paths so they read cleanly on macOS, Linux, and Windows.

If you want the short version of platform differences before going deeper, start with
[Platform Notes](Platform-Notes).

## What Lives Where

- Wiki: walkthroughs, operator examples, practical investigation flow
- Repo docs: API mappings, output contracts, release process, roadmap
- CLI help: command-specific usage via `azurefox <command> --help`

## Investigation Workflows

- [Axios - Post Exposure Azure Triage](Axios-Post-Exposure-Azure-Triage): a practical order for moving from
  scope confirmation into secrets, privilege, trust, and reachable workloads after a suspected
  exposure event

## Planned Wiki Areas

- [Command Guides](Command-Guides)
- FAQ / Known Limits
