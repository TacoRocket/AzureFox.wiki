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
- Orchestration: [Chains](Chains), [chains credential-path](Chains-Credential-Path),
  [chains deployment-path](Chains-Deployment-Path), [chains escalation-path](Chains-Escalation-Path),
  [All-Checks](All-Checks)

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
azurefox whoami --output table
```

Run a fast environment-shape check:

```bash
azurefox inventory --output table
```

Run a broader grouped sweep:

```bash
azurefox all-checks --output table
```

Run one section when you want a narrower grouped pass:

```bash
azurefox all-checks --section identity --output table
```

Run targeted follow-up when configuration, secrets, or data paths matter most:

```bash
azurefox arm-deployments --output table
azurefox env-vars --output table
azurefox keyvault --output table
azurefox tokens-credentials --output table
azurefox storage --output table
```

Run resource and network follow-up when the interesting path is a named deployment surface, service
boundary, or ingress path:

```bash
azurefox automation --output table
AZUREFOX_DEVOPS_ORG=<org-name> azurefox devops --output table
azurefox endpoints --output table
azurefox application-gateway --output table
azurefox network-effective --output table
```

Run compute follow-up when the important question is which workload, cluster, host, or offline disk
path matters first:

```bash
azurefox workloads --output table
azurefox app-services --output table
azurefox functions --output table
azurefox aks --output table
azurefox vms --output table
```

Run orchestration follow-up when you want either a targeted grouped path or a broad transitional
sweep:

```bash
azurefox chains credential-path --output table
azurefox chains deployment-path --output table
azurefox chains escalation-path --output table
azurefox all-checks --section identity --output table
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
- [From EvilTokens to AzureFox: Why Token Theft Can Become Azure Control](From-EvilTokens-to-AzureFox-Why-Token-Theft-Can-Become-Azure-Control):
  why EvilTokens-style token theft should be treated as an immediate Azure blast-radius question,
  and how AzureFox helps map the reachable identity, privilege, trust, and follow-on credential
  path from a live authenticated session

## Planned Wiki Areas

- [Command Guides](Command-Guides)
- FAQ / Known Limits
