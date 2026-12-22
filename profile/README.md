# gamAI — evidence first, then claims

**gamAI** is the software brand of **GAMA TRADE d.o.o.** (Bosnia and Herzegovina). We build the layer that makes
an AI agent's work checkable: a decision before the action, isolated execution, and a signed record a third party
can verify offline. Product surfaces: **gamAI Receipt**, **gamAI Sentinel**, the **GAMACODE** harness. Every number
below names a repository and a command.

## Three repositories that carry the argument

| Repository | Role | Reproduce |
|---|---|---|
| **[cua](https://github.com/gamai-io/cua)** | GUI grounding model + benchmark: **1,355/1,581 = 85.71 %** ScreenSpot-Pro — **GAMA-Cascade on the [official leaderboard](https://gui-agent.github.io/grounding-leaderboard)**; 36/40 real desktop | `python3 tools/score.py predictions_v7.json` |
| **[gama-mandate](https://github.com/gamai-io/gama-mandate)** | signed commitment per action, hash chain, offline verify (PyPI 1.0.58) | `pip install gama-mandate && python3 tools/claims.py --check` |
| **[evidence-first-agent-runtime](https://github.com/gamai-io/evidence-first-agent-runtime)** | the harness: proofgate, agent-immunity, crossnode-bench | see the repo's runbook |

## How to read this organisation

Every repository is one of three things, and the description says which:

- **Product** — code meant to run inside someone else's stack (none in production yet): `gama-mandate`,
  `gamai-tripwire`, `proofgate-runtime`, `gama-decision-os`, `dsc`.
- **Benchmark** — something that measures: `cua`, `agent-authz-bench`, `crossnode-bench`, `gamai-evals`,
  `claims-lint`.
- **Experiment** — written to answer one question, kept public on purpose: `polymorph`, `gama-cell`,
  `gama-offline`, `gama-fastpath`, `gama-l`.

## Names (product name → repository)

`gamAI Receipt` → `sigil-profile`, `sigil-tenant` · `gamAI Sentinel` → `gamai-tripwire` (PyPI) ·
`gamAI Mandate` → `gama-mandate` · `gamAI Decision OS` → `gama-decision-os` · `GAMACODE` → `evidence-first-agent-runtime`
and `gamai-skills`. Repository and package names were kept unchanged so links and installs keep working; the
product names are descriptive, not trademarks.

## What we do not have

No SOC 2, no ISO 27001, no independent pentest, no third-party evaluation, no SLA, one maintainer. Where a number
is unfinished it says so (see `cua/CLAIMS.md`, which lists the values we withdrew because we could not reproduce
them, and `floor-copilot`, which verifies **35 of 35** real supplier invoices that carry a totals block. Of the
60 PDFs in the corpus, 20 are delivery notes with no VAT line and 5 have no totals block at all; the repo
reports those as `no-totals` instead of counting them as failures. That number is internal consistency - the
printed net, VAT and total add up at 17 % - not a hand-checked transcription score, and the repo says so.)

## Licences

MIT for the receipt, detection and benchmark layers; Apache-2.0 where the repo says so. Model and dataset licences
are listed per item on Hugging Face.

## Language

53 models and 64 datasets for Bosnian, Croatian and Serbian under
[BH-Language-AI](https://huggingface.co/BH-Language-AI), with a BCS evaluation set in `bs/hr/sr`.

## Contact

admin@gamai.io · [gamai.io](https://gamai.io) (English) · [gamabalkan.io](https://gamabalkan.io) (Bosnian)

*Snapshot 3 December 2026 · 32 active public repositories (4 more are archived and stay archived) · the
cascade runs over open-weight Qwen 3.5 bases (8B/27B/32B); router, adapter and evaluation are ours. Count with
`gh repo list gamai-io --visibility public` - archived repositories are excluded on purpose, because a
repository we stopped maintaining is not a claim that it works.*
## Elsewhere

- **Site** — https://gamai.io
- **Hugging Face** — https://huggingface.co/BH-Language-AI
- **PyPI** — https://pypi.org/user/gamai/
- **dev.to** — https://dev.to/renatoschustdot
- **X** — https://x.com/gamai_io
- **LinkedIn** — https://www.linkedin.com/company/gamai-io/
- **ScreenSpot-Pro leaderboard** — https://gui-agent.github.io/grounding-leaderboard
- **ORCID** — https://orcid.org/0009-0007-2572-9841
- **OpenAlex** — https://openalex.org/A5160484440
- **Zenodo (DOI)** — https://doi.org/10.5281/zenodo.23920505
