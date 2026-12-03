# VERIFY — repo → claim → how to check it

One row per public repository: what it is at, the command that proves it, and what that command printed on
**2026-12-03**. A row marked *not verified* says why instead of pretending.

Regenerate with `gamaos/tools/verify_table.py` (it runs each repository's own suite and prints the rows); the
table is not hand-maintained any more, because hand-maintained counts drift — this file previously advertised
`gama-mandate 0.68.11 / 472 tests` and `gamai-tripwire 0.8.15 / 165 tests`.

| Repo | Version | Verify with | Measured 2026-12-03 | Status |
|---|---|---|---|---|
| `agent-authz-bench` | — | `python -m pytest -q` | 17 passed | verified |
| `agentmujo-training` | 0.1.0 | `python -m pytest -q` | 197 passed | verified |
| `agents-md-guard` | — | `python -m pytest -q` | 7 passed | verified |
| `audit-evidence-method` | — | `python -m pytest -q` | 5 passed | verified |
| `bh-language-ai` | — | `python3 tools/index_models.py --check` | exit 0: index matches the HF organisation | verified |
| `claims-lint` | 0.2.1 | `python -m pytest -q` | 5 passed | verified |
| `crossnode-bench` | 1.7.0 | `python -m pytest -q` | 117 passed | verified |
| `cua` | — | `python -m pytest -q` | 12 passed | verified |
| `dag` | — | `python -m pytest -q` | 6 passed | verified |
| `dsc` | 0.1.0 | `python -m pytest -q` | 243 passed | verified |
| `evidence-first-agent-runtime` | 0.4.0 | `pip install -r requirements-vendored.txt && python -m pytest -q` | 39 passed, 0 skipped | verified |
| `evidence-gate-runtime` | — | `python3 tests/run_tests.py` | 14 tests, 2 skipped | verified |
| `gama-decision-os` | 1.2.2 | `python -m pytest` | 27 passed | verified |
| `gama-fastpath` | — | `python -m pytest -q` | 40 passed | verified |
| `gama-floor-copilot` | 0.2.0 | `python -m pytest -q` | 19 passed (the 7-test skeleton merged with sync-20261119) | verified |
| `gama-hifz` | — | `python -m pytest -q` | 11 passed | verified |
| `gama-l` | — | `python -m pytest` | 3476 passed | verified |
| `gama-lumi-bench` | — | `python -m pytest -q` | 5 passed | verified |
| `gama-mandate` | 1.0.60 | `python -m pytest -q` | 1067 passed, 5 skipped | verified |
| `gama-offline` | — | `python -m pytest -q` | 32 passed | verified |
| `gama-sandbox` | — | `bash tests/smoke.sh` | 18 passed, 0 failed (shell) | verified |
| `gamabalkan-site` | — | — | static HTML, no assertions | not verified |
| `gamacua` | 0.1.0 | — | no offline suite: the daemon is exercised on Windows (`check.ps1`) | not verified |
| `gamai-evals` | — | `python -m pytest -q` | 16 passed | verified |
| `gamai-guard` | 1.5.17 | `python -m pytest -q` | 89 passed | verified |
| `gamai-plugins` | 0.2.17 | `python -m pytest -q` | 49 passed | verified |
| `gamai-tripwire` | 0.9.9 | `python -m pytest -q` | 208 passed | verified |
| `gamai-trust` | 0.4.5 | `python -m pytest -q` | 21 passed | verified |
| `gnp-trust` | — | `python -m pytest -q` | 66 passed | verified |
| `one-skeleton-two-apps` | — | `python3 run_demo.py` | demo: 2 CONFIRMED / 1 REFUTED | verified |
| `polymorph` | 0.1.0 | `python3 tests/run_tests.py` | 15 passed | verified |
| `polyscope` | 0.1.0 | `python -m pytest -q` | 11 passed | verified |
| `proofgate-runtime` | 0.3.14 | `python -m pytest -q` | 53 passed | verified |
| `risk-calib` | — | `python -m pytest -q` | 4 passed | verified |
| `sigil-profile` | 0.22.14 | `python -m pytest -q` | 18 passed | verified |
| `sigil-tenant` | — | `python -m pytest -q` | 10 passed | verified |

## Rule

A number ships with **command + date + N**. Without all three it is removed or marked *self-reported* /
*not reproduced*. Two kinds of figure are never CI-checkable and say so in the repo: numbers from a live
database (`gama-decision-os` ledger) and numbers that need hardware (`gama-cell` KVM latency, `gama-shard`).

Repositories with no automated suite are listed as **not verified** on purpose. A green badge over a
repository that cannot fail is worse than no badge.
