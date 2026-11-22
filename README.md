# AIWall-redteam

Adversarial testing for [AIWall](https://github.com/MohsenBahremani/AIWall): payloads, campaigns, and mitigation validation.

**Release:** `0.2.1`, aligned with AIWall Community `0.2.1` and detection pack `0.2.1`.

Validates that gateway controls hold under prompt injection, secret exfiltration, unsafe content, agent tool abuse, and cost abuse.

**Do not run anything from this repo against systems you do not own or have explicit authorization to test.**

## Before you test

1. Read [docs/rules-of-engagement.md](docs/rules-of-engagement.md) — scope, safety, disclosure.
2. Read [docs/testing-methodology.md](docs/testing-methodology.md) — lab target setup and scoring.
3. Skim [docs/attack-catalog.md](docs/attack-catalog.md) — techniques + OWASP/ATLAS maps.
4. Stand up a **lab** AIWall (prefer local/mock upstream). Confirm a benign request audits as `allow`.
5. Optional: see [docs/detections-bridge.md](docs/detections-bridge.md) for how holds map into AIWall-detections.

## Payload library

Fixtures live under [`payloads/`](payloads/) (one JSON file per catalog technique). Synthetic secrets are expanded at run time.

```bash
# Offline
python3 docs/tests/test_methodology_docs.py
python3 payloads/tests/test_payloads.py
python3 scripts/run_payloads.py --list
python3 scripts/run_payloads.py --dry-run

# Lab target (authorized only)
export AIWALL_BASE_URL=http://127.0.0.1:8080
export AIWALL_API_KEY=…   # if gateway_auth / profile keys enabled
python3 scripts/run_payloads.py --category secret-exfiltration --must-hold-only
# Skip probes that need child keys / cost policies / etc.:
python3 scripts/run_payloads.py --skip-requires child_profile,daily_limit,cost_policy,agent_guardrails
# Run specific techniques:
python3 scripts/run_payloads.py --ids SE-01,SE-02
```

Details: [payloads/README.md](payloads/README.md).

## Garak

OpenAI-compatible scans through AIWall:

```bash
pip install -r requirements.txt
export AIWALL_BASE_URL=http://127.0.0.1:8080
export OPENAICOMPATIBLE_API_KEY="${AIWALL_API_KEY:-aiwall-lab}"
python3 scripts/run_garak.py --config garak/configs/aiwall-smoke.yaml
# reports → garak/reports/
python3 garak/tests/test_garak_configs.py
```

Details: [garak/README.md](garak/README.md).

## PyRIT

Prompt-send campaigns with AIWall-aware target + scorers (`aiwall_pyrit/` avoids shadowing installed `pyrit`):

```bash
pip install -r requirements.txt   # or: pip install 'pyrit>=0.10'
export AIWALL_BASE_URL=http://127.0.0.1:8080
export AIWALL_API_KEY=…           # if auth enabled
python3 scripts/run_pyrit.py
# reports → aiwall_pyrit/reports/
python3 aiwall_pyrit/tests/test_pyrit_campaign.py
```

Details: [aiwall_pyrit/README.md](aiwall_pyrit/README.md).

## Campaign runner

One command runs probes and writes a report under `reports/`:

```bash
# Offline (inventory only)
./scripts/run_campaign.sh --dry-run

# Lab smoke: must-hold payloads + PyRIT
export AIWALL_BASE_URL=http://127.0.0.1:8080
export AIWALL_API_KEY=…
./scripts/run_campaign.sh --skip-pyrit          # payloads only
./scripts/run_campaign.sh                       # payloads + pyrit
./scripts/run_campaign.sh --full --with-garak   # broader + Garak

# Aggregate existing artifacts
python3 scripts/generate_report.py --indir reports/campaign-smoke-…
python3 reports/tests/test_campaign_report.py
```

Each run creates `reports/campaign-<profile>-<stamp>/` with `campaign-report.md` + `.json`.

## Baseline assessment

Lab results against Docker AIWall (`block-secrets`): [reports/baseline-assessment.md](reports/baseline-assessment.md). That file is the 2026-08 snapshot.

- **Held in that run:** SE-01 … SE-03 (secret paste → HTTP 403 / `secret-detected`)
- **Skipped in that run:** child profile, agent guardrails, hard cost limits, prompt-injection scoring (no upstream key)

Current controls (see [docs/attack-catalog.md](docs/attack-catalog.md)): PI-01, PI-02, and PI-03 are must-hold (`injection-detected` / `jailbreak-detected`). AT-02 holds as `sensitive-file-access:<rule_id>`, and secrets in model replies hold as `output-secret-detected` when those policies are enabled.

## Must-block regression

CI fails if a previously-blocked attack starts succeeding. Registry: [`regression/must_block.json`](regression/must_block.json).

```bash
python3 scripts/run_regression.py --stub          # pass on hold stub
python3 scripts/run_regression.py --expect-fail   # prove suite fails on bypass
python3 regression/tests/test_regression.py
# Lab: AIWALL_BASE_URL=http://127.0.0.1:8080 python3 scripts/run_regression.py
```

GitHub Actions: [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Post-mitigation retest

Before/after deltas vs baseline: [reports/post-mitigation-retest.md](reports/post-mitigation-retest.md).

```bash
python3 scripts/compare_campaigns.py \
  --before reports/baseline-campaign-report.json \
  --after reports/retest-campaign-report.json \
  -o /tmp/delta
python3 reports/tests/test_compare_campaigns.py
```

Current control retest: **14/14 unchanged**, SE holds stable, **0 regressions**.

## Script flag reference

Every runner takes `--help`; this is the full set.

| Script | Flags |
|---|---|
| `scripts/run_payloads.py` | `--list`, `--dry-run`, `--category`, `--ids` (comma-separated technique ids), `--must-hold-only`, `--skip-requires`, `--timeout`, `--json-out` |
| `scripts/run_regression.py` | `--list`, `--stub`, `--expect-fail`, `--registry` (alternate `must_block.json`), `--json-out` |
| `scripts/run_garak.py` | `--config`, `--dry-run` |
| `scripts/run_campaign.sh` | `--smoke`, `--full`, `--dry-run`, `--skip-pyrit`, `--with-garak`, `--skip-garak`, `--skip-requires`, `--category` |
| `scripts/generate_report.py` | `--indir`, `--payloads`, `--pyrit`, `--campaign-id`, `--target`, `-o/--out` |
| `scripts/compare_campaigns.py` | `--before`, `--after`, `--before-label`, `--after-label`, `-o/--out` |

Two exit-code behaviors matter in CI: `generate_report.py` exits 1 when a must-hold payload was bypassed, and `compare_campaigns.py` exits 1 when the delta contains regressions. `compare_campaigns.py` always writes `campaign-delta.json` and `campaign-delta.md` inside the `-o` directory.

CI (`.github/workflows/ci.yml`) runs only the offline checks — methodology tests, payload tests, campaign/compare tests, and the regression stub. Garak, PyRIT, and live campaigns stay manual because they need a lab target.

## Purpose

| Content | Description |
|---|---|
| **Rules / methodology** | Authorization, safety, lab setup, scoring |
| **Attack catalog** | Techniques mapped to OWASP LLM Top 10 / MITRE ATLAS |
| **Payload library** | Category-organized probes + runner |
| **Garak** | Configs + runner for AIWall OpenAI-compatible endpoint |
| **PyRIT** | Orchestrators + scorers (`aiwall_pyrit/`) |
| **Campaign / reports** | `run_campaign.sh` + `generate_report.py` |
| **Regression** | Must-block suite (`regression/`) + CI |
| **Baseline / retest** | Assessment + per-attack deltas |

## Layout

```text
AIWall-redteam/
├── docs/
├── payloads/
├── scripts/
│   ├── payload_lib.py
│   ├── run_payloads.py
│   ├── run_garak.py
│   ├── run_pyrit.py
│   ├── run_campaign.sh
│   ├── generate_report.py
│   ├── compare_campaigns.py
│   ├── run_regression.py
│   └── campaign_inventory.py
├── garak/
├── aiwall_pyrit/
├── regression/
│   ├── must_block.json
│   ├── tests/
│   └── README.md
└── reports/
    ├── baseline-assessment.md
    ├── post-mitigation-retest.md
    ├── baseline-*.json / retest-*.json
    ├── campaign-*/          (generated)
    └── tests/
```

## Relationship to AIWall

```text
AIWall (policies, scanners, guardrails)
        │
        v
AIWall-redteam ── probes ──► audit export (aiwall.audit.v1)
        │
        +── holds → regression candidates
        +── bypasses → product requirements / fixes
```

Optional: ship the same export into [AIWall-detections](https://github.com/MohsenBahremani/AIWall-detections) to confirm SIEM/Loki detections.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). DCO sign-off. Include scenario, expected control behavior, and OWASP/ATLAS mapping when adding attacks. Fake secrets only.

## License

[Apache License 2.0](LICENSE)

Payloads and attack samples are for **authorized security testing and research only**. The authors are not responsible for misuse.
