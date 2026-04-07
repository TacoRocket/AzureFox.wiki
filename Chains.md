# `chains`

`chains` is the grouped path command for targeted multi-command execution and operator-first path
review.

Use it when the interesting Azure story is not hidden in one table, but in how several already
shipped commands fit together.

## What This Command Gives You

- a grouped attack-path view built from already-exported AzureFox evidence
- faster answers when the real story lives across several commands
- one readable path row instead of scattered clues across multiple exports
- the likely target, current confidence boundary, and next review step in one place

## Run It

The shipped family is intentionally narrow today: `credential-path`.

```bash
azurefox chains credential-path --output table
```

For saved structured output:

```bash
azurefox chains credential-path --output json
```

## Example Table Output

Current `chains` output is the `credential-path` family, so a typical row looks like:

| priority | asset | setting | target | target resolution | visible targets | next review | note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `high` | `func-orders` | `PAYMENT_API_KEY` | `keyvault` | `named match` | `kvlabopen01` | Check vault access path and referenced secret use. | Named target matched visible inventory. |

That is the intended experience: one joined row that shows the source clue, likely target,
confidence level, and the next review step in one place.

## When To Use It

- when several commands already hint at one path and you want AzureFox to assemble the first honest
  review set for you
- when a credential-shaped clue is more important than any one flat command output
- when you need the next target story, confidence boundary, and follow-up step now

## What To Look For

- exact named target matches
- narrowed candidate targets when the dependency is not fully confirmed
- `visibility blocked` rows that tell you where not to over-trust the grouped result
- short next-review guidance that makes the right follow-up obvious
- the top rows first, because the output is meant to be read as a priority queue

## What The Table Usually Shows

The current shipped family is `credential-path`, so the grouped table is built around path rows
such as:

- `priority` for stack ranking
- source `asset` and `setting`
- likely `target`
- `target resolution` and `visible targets` for the confidence boundary
- `next review` for the immediate follow-up command
- a short `note` explaining why the row landed where it did

That shape is intentional. A chain row should read like a joined answer: what the clue is tied to,
how strong the target story is, and where the operator should go next.

## Why It Matters

Many real Azure attack paths are not hidden inside one table.

`chains` turns scattered evidence into a next-step review set without pretending AzureFox proved
more than it really did. Its value is not replacing the underlying commands. Its value is helping
you move from a visible clue to the right next target faster.

It does that by joining exported evidence from the supporting commands into one easier-to-read path
row. Instead of leaving a secret clue, workload clue, or config clue isolated in its source
command, `chains` attempts to pull the likely downstream resource forward and put the issue,
candidate target, and confidence boundary in the same view.

This is where chaining stops being theoretical. The command exists to get the strongest path in
front of the operator quickly and make the next move obvious.

## Why Chains Earns A Place

The command-chaining notes behind this page treat `chains` as a curated orchestration layer, not a
replacement for subcommands.

That model fits AzureFox well because:

- chain families are grounded in recognizable cloud problems such as credential abuse, deployment
  abuse, and workload-identity misuse
- AzureFox already has the evidence surfaces needed to tell a shorter, more honest next-step story
- the grouped result saves manual stitching without hiding where current visibility stops
- the output feels like an operator-facing path surface instead of a theoretical note spread across
  several separate tables

The current product reasoning behind `chains` tracks closely with broader cloud guidance about
credential exposure, CI/CD abuse, non-human identities, and attack-path prioritization:

- [MITRE ATT&CK Cloud Matrix](https://attack.mitre.org/matrices/enterprise/cloud/)
- [OWASP Non-Human Identities Top 10](https://owasp.org/www-project-non-human-identities-top-10/)
- [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/)
- [Microsoft Defender for Cloud attack paths](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path)
- [NSA Top Ten Cloud Security Mitigation Strategies](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3699169/nsa-releases-top-ten-cloud-security-mitigation-strategies/)

## What Should Stand Out First

- exact named target matches first
- rows that already point toward the strongest and most immediate Azure path
- narrowed candidate rows after that
- blocked-visibility rows below exact matches
- short next-review guidance on every row

The strongest rows should rise first because this command is built for rapid triage, not for
cataloging every possible path with equal weight.

## If You See..., Go Next To...

- If you see `target resolution = named match` for a Key Vault-backed setting, go next to
  [Keyvault](Keyvault) because it shows the visible vault boundary behind that reference.
- If you see a credential-shaped database row, go next to [Databases](Databases) because it
  confirms the server inventory, endpoint naming, and visible database context behind the path
  clue.
- If you see `visibility blocked`, go next to the affected flat command because that command is the
  shortest place to confirm the permission gap before you trust any follow-on target story.

## Current Chain Families

The current shipped family is:

- [credential-path](Chains-Credential-Path)

Future family directions already called out in the chaining notes are:

- `deployment-path`
- `workload-identity-path`

Those are useful expectations for where the category can grow, but this page should stay explicit
that only `credential-path` is live today.

## What To Do Next

- Start with the top rows first because they are meant to be your first attack-path queue.
- Prefer exact named-target rows before narrowed candidates.
- Treat `visibility blocked` as a stop sign, not a cue to guess.
- Use `chains` to narrow the next review target, then validate it in the matching flat command or
  the specific chain-family page.

## Boundary

`chains` is a grouped operator command.

It should show defensible path stories using already-shipped evidence surfaces. It is not a secret
retrieval command, speculative join engine, or a broad grouped sweep replacement for every command.
