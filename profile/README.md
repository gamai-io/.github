# gamAI — evidence first, then claims

**gamAI** is the software brand of **GAMA TRADE d.o.o.** (Bosnia and Herzegovina). We build the layer that makes
an AI agent's work checkable: a decision before the action, isolated execution, and a signed record a third party
can verify offline. Lead product: **GAMACODE** (`gama-harness`) — the free, self-hosted AI agent for your own
machine. Around it: **Decision OS**, **Mandate / Receipt**, **CUA / CUA+** and **BH-Language-AI** models.

## Start here — GAMACODE first

| Repository | Role | Get it / reproduce |
|---|---|---|
| **[GAMACODE — gama-harness](https://github.com/gamai-io/gama-harness)** | Free, self-hosted AI agent: **66 tools**, BYOK **8 providers**, local UI/PWA, streaming, sessions, MCP gateway + ACP stdio, approvals, secret redaction. Apache-2.0; **active development (beta)**, v1.65.2 | `pip install gama-harness` · [site](https://gamai.io/gamacode-en.html) · [PyPI](https://pypi.org/project/gama-harness/) · [HF Space](https://huggingface.co/spaces/BH-Language-AI/gamacode) |
| **[cua](https://github.com/gamai-io/cua)** | GUI grounding model + benchmark: **1,355/1,581 = 85.71 %** ScreenSpot-Pro — **GAMA-Cascade on the [official leaderboard](https://gui-agent.github.io/grounding-leaderboard)**; raw predictions + scorer | `python3 tools/score.py predictions_v7.json` |
| **[gama-mandate](https://github.com/gamai-io/gama-mandate)** | Signed commitment per action, one-shot grants, hash chain, offline verify (PyPI `gama-mandate` 1.2.2) | `pip install gama-mandate && python3 tools/claims.py --check` |
| **[gama-cua](https://github.com/gamai-io/gama-cua)** | **CUA+ (in development):** one repo for the HC/2 desktop daemon, verified desktop actions over MCP (12 tools, v1.0.0, receipts, 5 NOCA-inspired controls) and ScreenSpot-Pro 85.71 % grounding evidence (formerly `gamacua` + `hc2` + `cua` runtime) | `pip install gamacua` (PyPI alias) · `github.com/gamai-io/gama-cua` |

GAMACODE is **the harness that does not lie about being done**: Decision OS decides before the tool call,
Mandate binds one approval to the exact effect, and SIGIL records a receipt anyone can verify offline.
Benchmarks in [docs/BENCHMARKS.md](https://github.com/gamai-io/gama-harness/blob/main/docs/BENCHMARKS.md) are
measured on the full development harness (not the 66-tool public build), with small-sample caveats and no
independent audit.

## How to read this organisation

Every repository is one of three things, and the description says which:

- **Product** — code meant to run inside someone else's stack: `gama-harness` (GAMACODE), `gama-mandate`,
  `gamai-tripwire`, `proofgate-runtime`, `gama-decision-os`, `dsc`, `gama-cua` (formerly `gamacua`; PyPI `gamacua` alias).
- **Benchmark** — something that measures: `cua`, `agent-authz-bench`, `crossnode-bench`, `gamai-evals`,
  `claims-lint`.
- **Experiment** — written to answer one question, kept public on purpose: `polymorph`, `gama-cell`,
  `gama-offline`, `gama-fastpath`, `gama-l`.

## Names (product name → repository)

`GAMACODE` → `gama-harness` · `gamAI Receipt` → `sigil-profile`, `sigil-tenant` · `gamAI Sentinel` →
`gamai-tripwire` (PyPI) · `gamAI Mandate` → `gama-mandate` · `gamAI Decision OS` → `gama-decision-os` ·
`CUA+` (in development) → `gama-cua` (formerly `gamacua`; includes `hc2`). Existing PyPI `gamacua` installs and
the MCP registry name `io.github.gamai-io/gamacua` keep working (alias); the product names are descriptive, not trademarks.

## What we do not have

No SOC 2, no ISO 27001, no independent pentest, no third-party evaluation, no SLA, one maintainer. Where a number
is unfinished it says so (see `cua/CLAIMS.md`, which lists the values we withdrew because we could not reproduce
them, and `floor-copilot`, which verifies **35 of 35** real supplier invoices that carry a totals block. Of the
60 PDFs in the corpus, 20 are delivery notes with no VAT line and 5 have no totals block at all; the repo
reports those as `no-totals` instead of counting them as failures. That number is internal consistency - the
printed net, VAT and total add up at 17 % - not a hand-checked transcription score, and the repo says so.)

## Licences

Apache-2.0 for GAMACODE/gama-harness; MIT for the receipt, detection and benchmark layers; Apache-2.0 where the
repo says so. Model and dataset licences are listed per item on Hugging Face.

## Language

**67 model repositories and 75 datasets** for Bosnian, Croatian and Serbian under
[BH-Language-AI](https://huggingface.co/BH-Language-AI) (23 Dec 2026), with a BCS evaluation set in `bs/hr/sr` —
including models trained from scratch and fine-tuned agents.

## Contact

admin@gamai.io · [gamai.io](https://gamai.io) (English) · [gamabalkan.io](https://gamabalkan.io) (Bosnian)

*Snapshot 26 December 2026 · 43 public repositories in the organisation (38 active, 5 archived) · the CUA cascade runs over open-weight
Qwen 3.5 bases (8B/27B/32B); router, adapter and evaluation are ours. Count with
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
