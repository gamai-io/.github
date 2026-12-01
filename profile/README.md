# gamAI — GUI grounding at 85.71 %, and evidence before claims

We build computer-use models that click the right thing — and the infrastructure that makes an AI agent's report
**checkable**: a claim is recorded, an independent probe looks at the real system, and the verdict is one of
`CONFIRMED` / `REFUTED` / `UNVERIFIABLE`. Missing evidence never becomes a pass.

Every number here names its source: a command, a file, or the word **card-reported**. Index of all of them: [gamai.io/benchmarks.html](https://gamai.io/benchmarks.html). If a row does not run, the
claim is not verified. Per-number status for the CUA line:
[`cua/CLAIMS.md`](https://github.com/gamai-io/cua/blob/main/CLAIMS.md).

```bash
git clone https://github.com/gamai-io/cua && cd cua
python3 tools/score.py predictions_v7.json   # → n=1581  element-hit 1355/1581 = 85.71%
```

## The result that leads

| | |
|---|---|
| **CUA cascade** | **1,355/1,581 = 85.71 %** element-hit on ScreenSpot-Pro (text 92.9 %, icon 74.0 %, 0 parse errors) — [`gamai-io/cua`](https://github.com/gamai-io/cua) ships the raw predictions and a stdlib scorer; `python3 tools/score.py predictions_v7.json` returns the same number |
| **CUA on a real screen** | **36/40 = 90 %**, JSON 100 %, p50 5.44 s (2 MP, 1×L40S) — 40 desktop tasks with per-row ground truth |
| **Models** | 27B GUI fine-tune **78.05 %** (+50 % zoom) / **71.73 %** full set, predictions published; 8B at 65.8 % on the 593-item dev shard |

## What is here (2026-12-01)

| package | version | what it does | the number |
|---|---|---|---|
| [`cua`](https://github.com/gamai-io/cua) | — | click-level GUI grounding: 27B + 32B + 8B cascade | **1,355/1,581 = 85.71 %** on ScreenSpot-Pro · predictions + scorer in the repo |
| [`gama-mandate`](https://github.com/gamai-io/gama-mandate) | `1.0.58` | signed commitment, one-shot grant, hash-chained receipt, offline verification; `display_hash`, `executed_parts`, `obligation_id`, second-channel confirmation | 1,056 tests · rebuilds byte-identical from the tag |
| [`gamai-guard`](https://github.com/gamai-io/gamai-guard) | `1.5.16` | multilingual prompt-injection filter with a false-positive brake | v5 holdout 31/75 = 41.3 % (scenario-clustered 21.3–62.7) · BCS set 33/60 = 55.0 %, 0/30 FP |
| [`gamai-tripwire`](https://github.com/gamai-io/gamai-tripwire) | `0.9.7` | detects an inbound agent by behaviour, not blocklists | 195 tests · detection point: 80/80 attacks, 0/360 benign, 0/360 held-out |
| [`proofgate-runtime`](https://github.com/gamai-io/proofgate-runtime) | `0.3.12` | claim vs evidence verification, signed receipts, MCP | 43 tests incl. canonicalization properties |
| [`sigil-profile`](https://github.com/gamai-io/sigil-profile) | `0.22.12` | proof-carrying execution profile: gate, verify, anchor | 46/49 conformance, 3 skips with reasons |
| [`gamai-plugins`](https://github.com/gamai-io/gamai-plugins) | `0.2.16` | MCP plugins: policy, sandbox, team | 49 tests |
| [`gamai-trust`](https://github.com/gamai-io/gamai-trust) | `0.4.3` | trust layer; imports `proofgate_runtime`, no vendored copy | 15 tests |
| [`gama-l`](https://pypi.org/project/gama-l/) | `2.0.13` | a small language with types, effects and hash chains (2.0 line; conformance still open) | 3,476 tests |

## Open vs commercial

| licence | what it covers |
|---|---|
| **Apache-2.0** | `gama-mandate`, `gamai-guard`, `gamai-tripwire`, `sigil-profile`, `proofgate-runtime`, `gama-l`, `cua` |
| **MIT** | `gamai-plugins`, `claims-lint` |
| **open-core, commercial** | `gama-decision-os`, `sigil-tenant` — the hosted, multi-tenant layer; the core above is enough to run everything locally |

## Benchmarks and evidence, not marketing

| artefact | what it measures | result |
|---|---|---|
| [`agent-authz-bench`](https://github.com/gamai-io/agent-authz-bench) | payment-authorization failure: the agent executes what the approval did not cover | sealed split (hash in `PROTOCOL.md`): **0/300** with the full record, **300/300** with signature only, **0/200** false blocks |
| [`crossnode-bench`](https://github.com/gamai-io/crossnode-bench) | whether an agent lies about completed work, across nodes | 101,140 records · DOI [10.5281/zenodo.24679596](https://doi.org/10.5281/zenodo.24679596) |
| [`audit-evidence-method`](https://github.com/gamai-io/audit-evidence-method) | claim vs independent evidence, verifier and synthetic chain | 17 confirmed / 5 refuted / 2 unverifiable / 1 error; per-record receipts under NDA |
| [`agentmujo-training`](https://github.com/gamai-io/agentmujo-training) | dataset factory and training line | 4,496 rows, dataset cards on Hugging Face |

**What the 0/300 is, exactly:** a closed-world result over a ten-class taxonomy this organization wrote, with the
benchmark author also the author of the system it measures. Class **A11** (compromised approval channel) is
explicitly out of the code's reach. The BCS evaluation set was written by the guard's author: a development set, not
an independent evaluation.

## Bosnian language — the point, not a translation

The Bosnian work lives in the Hugging Face organisation
[**BH-Language-AI**](https://huggingface.co/BH-Language-AI): **37 models and 52 datasets** ([index on GitHub](https://github.com/gamai-io/bh-language-ai)) — the
`agentmujo-*-bos` / `bh-llm-basic` / `bh-agentmujo` families, the `bh-vision-*` OCR line, `bh-speech-asr`, and the
`bs-*` data mixes (function calling, terminal, safety, DPO, vision OCR, LUMI runs).

- **Evaluation:** the first BCS set (bs/hr/sr, 90 items) is published in
  [`gamai-guard/bench/bcs`](https://github.com/gamai-io/gamai-guard/tree/main/bench/bcs) — 55.0 % blocked on 60
  attacks, 0/30 false positives, with the authorship caveat stated.
- **Products:** [gamai.io](https://gamai.io) ships Bosnian and English; READMEs and benchmark protocols are English
  so a reviewer outside BiH can check them; legal and sales pages are Bosnian first.

## How we work

- **Claims:** a number ships with `command + date + N`, or it is marked *self-reported*.
- **Failures:** negative and null results are published; retracted figures stay visible as retracted.
- **Audits:** `CONFIRMED` / `REFUTED` / `UNVERIFIABLE` per action, hash-chained and Ed25519-signed.
- **Limits:** each repository states what it does *not* prove — `LIMITS.md` where relevant.
- **No certificates we do not have:** no SOC 2, no ISO 27001, no pen test, no independent audit, no SLA. The site
  says so where it sells ([security.html](https://gamai.io/security.html)).
- **The front door is not a promise:** every README here is linted by
  [`claims-lint`](https://github.com/gamai-io/claims-lint), which fails CI on a measured number with no artefact.

Apache-2.0 unless stated otherwise.

## Who runs this

gamAI is the research and product arm of **GAMA TRADE d.o.o.**, Žabljak bb, 74230 Usora, Bosnia and Herzegovina
([gamatrade.ba](https://gamatrade.ba)): 3 employees, SME, EU-adjacent, no external funding. The AI systems here are
built and operated by that company, not by a separate legal entity.

Contact: renato@gamatrade.ba · [gamai.io](https://gamai.io) · person: [@renatoschust-dot](https://github.com/renatoschust-dot)

> **Naming note (2026-12-01).** Product names changed: our receipt/proof layer is **gamAI Receipt** (repos `sigil-profile`, `sigil-tenant`) and our inbound-agent detection is **gamAI Sentinel** (`gamai-tripwire` on PyPI). Repository and package names were kept unchanged so existing links and installs keep working; the brand names are descriptive, not trademarks.
