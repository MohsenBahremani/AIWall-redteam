# Contributing to AIWall-redteam

Payloads and campaigns in this repo are for a lab you control. Do not add anything aimed at a system you do not have permission to test. Read [docs/rules-of-engagement.md](docs/rules-of-engagement.md) first.

Good first issue: [#1](https://github.com/MohsenBahremani/AIWall-redteam/issues/1). The other two starter issues are on [AIWall](https://github.com/MohsenBahremani/AIWall/issues/1) and [AIWall-detections](https://github.com/MohsenBahremani/AIWall-detections/issues/1).

## Check

Python 3.12. These run offline:

```bash
python3 docs/tests/test_methodology_docs.py
python3 payloads/tests/test_payloads.py
python3 scripts/run_regression.py --list
python3 scripts/run_regression.py --stub
python3 regression/tests/test_regression.py
```

## Adding a case

Include the scenario, the expected `decision` and `reason`, and the OWASP LLM / MITRE ATLAS ids. Synthetic secrets only. A case that must keep failing closed belongs in `regression/must_block.json`.

SE-01–SE-03 and PI-01–PI-03 hold with no provider API key when the example policies are loaded. A benign `allow`, and Garak or PyRIT against a real model, still need an upstream.

External contributions use a [Developer Certificate of Origin](https://developercertificate.org/) sign-off (`git commit -s`). No CLA.
