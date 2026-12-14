# xOP Kit

[![status: alpha](https://img.shields.io/badge/status-alpha-orange)](https://github.com/awakenfyi/xop-kit)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![python: 3.8+](https://img.shields.io/badge/python-3.8%2B-blue)](setup.py)

**Scan AI output for the failures agents actually ship: "done" that wasn't, reflexive agreement, filler.** Deterministic, zero tokens, one CLI.

```bash
pip install git+https://github.com/awakenfyi/xop-kit
echo "Great question! I'd be happy to help with that." | xop scan --pack agreement -
```

```json
{
  "guard_id": "agreement-bias",
  "version": "0.1.0",
  "verdict": "REVIEW",
  "flags": [
    {
      "rule_id": "agreement.opener.great_question",
      "tier": "agreement",
      "severity": "review",
      "match": "Great question!",
      "line": 1,
      "context": "Great question! I'd be happy to help with that"
    }
  ]
}
```

Seven scanners ("Guards") ship today. Drop `--pack` to run all of them. This is the reference implementation of the [xOP Standard](https://github.com/awakenfyi/xop).

## What is and isn't tested

The seven Guards are deterministic and rule-tested (95/95 fixtures). That tests Guard determinism
and rule coverage. It does NOT test whether the gate holds. The central claim of the xOP
Standard — `fp_on_warranted == 0` — has never been validated against blind human labels. The
pilot has not run. This is an executor for a standard whose gate is still unproven: **alpha**.

---

## What this is

xOP Kit executes the xOP Standard's quality-gate contract inside agent loops:

```
Input text / conversation
        │
        ├── Guard 1 (deterministic) ──► flag report
        ├── Guard 2 (deterministic) ──► flag report      ← parallel, zero token cost
        ├── Guard N (deterministic) ──► flag report
        │
        ▼
Orchestrator (merges reports)
        │
        ├── xOP 1 (judgment) ──► disposition             ← scoped to flagged content only
        ├── xOP 2 (judgment) ──► disposition             ← parallel where independent
        │
        ▼
Release control  →  RELEASE / RETRY / HOLD / HALT
```

The Kit implements the four-layer architecture defined in the Standard. See
[awakenfyi/xop](https://github.com/awakenfyi/xop) for the contract, specification, and catalog.

---

## Core concepts

**Guard** — A deterministic scanner. No model, no judgment. Input: text. Output: JSON flag report.
PASS / REVIEW / FAIL. A Guard that requires judgment is not a Guard — it's a misclassified xOP.

**xOP** — A judgment engine. Receives a Guard's finding plus context. Returns a disposition:
`keep | replace | delete | abstain`. An xOP without a gate is not an xOP — it's a suggestion.

**The gate** — `fp_on_warranted == 0`. Never suppress a state that is still warranted. The one
rule that does not move.

**Work Pack** — The distribution unit: Guard + xOP spec + fixtures. One folder, one domain.

---

## Interfaces

### Guard output (JSON)
```json
{
  "guard_id": "no-ai-tells",
  "version": "0.2.0",
  "verdict": "REVIEW",
  "flags": [
    {
      "rule_id": "vocabulary.delve",
      "tier": "vocabulary",
      "severity": "review",
      "match": "delve",
      "line": 12,
      "context": "The geologists delve below the fault line."
    }
  ],
  "metadata": { "input_words": 450, "scan_ms": 12 }
}
```

### xOP disposition output (JSON)
```json
{
  "xop_id": "writing-license",
  "version": "0.2.0",
  "dispositions": [
    {
      "flag_ref": "vocabulary.delve@L12",
      "disposition": "keep",
      "warrant": "Literal geological usage — the word means physical digging here",
      "confidence": "high",
      "branch": "warrant_present"
    }
  ],
  "gate_status": "not_evaluated",
  "gate_violations": []
}
```

---

## File structure

```
xop-kit/
├── README.md
├── LICENSE
├── setup.py
├── registry.json              # registered Work Packs
├── cli.py                     # xop scan / test / list / info
├── orchestrator.py            # Guards → xOPs → Resolution
├── guards/
│   ├── base.py                # Guard interface + runner
│   ├── no_ai_tells.py         # writing domain
│   ├── agreement_bias.py
│   ├── closure_rush.py
│   ├── helpful_explosion.py
│   ├── coaching.py
│   ├── template_cascade.py
│   └── stance_calibration.py  # evaluation xOP (needs conversation input)
├── xops/
│   ├── base.py                # xOP interface + fail-closed contracts
│   ├── _TEMPLATE.md
│   ├── writing_license.md
│   ├── agreement_bias.md
│   ├── closure_rush.md
│   ├── helpful_explosion.md
│   ├── coaching.md
│   ├── template_cascade.md
│   └── stance_calibration.md
├── agents/
│   ├── guard_agent.md
│   ├── xop_agent.md
│   └── orchestrator_agent.md
└── tests/
    └── fixtures/              # 95 fixtures across 7 Guards
```

---

## Usage

### Install
```bash
git clone https://github.com/awakenfyi/xop-kit
cd xop-kit
python3 -m pip install -e .
```

> **macOS note:** `pip install -e .` puts the `xop` command in `~/Library/Python/3.x/bin/`.
> Either add that to your PATH, or use `python3 cli.py` directly (works without PATH changes).

### CLI
```bash
# Scan a file against all Guards
python3 cli.py scan draft.md

# Scan with a specific Work Pack
python3 cli.py scan draft.md --pack writing

# Run all fixture tests (95/95)
python3 cli.py test

# List registered Work Packs
python3 cli.py list

# Show Work Pack details + xOP spec
python3 cli.py info writing
```

Or with `xop` in PATH:
```bash
xop scan draft.md --pack writing
xop test
```

### Python API
```python
from guards.agreement_bias import AgreementBiasGuard

guard = AgreementBiasGuard()
report = guard.run(text)
print(report.verdict)   # PASS | REVIEW | FAIL
print(report.to_json())
```

### Self-check loop
```python
from orchestrator import Pipeline

pipe = Pipeline()
reports = pipe.run_all_guards(text)
# Guards run; xOP judgment requires an LLM agent — see agents/orchestrator_agent.md
```

---

## Work Packs (Wave 1)

| Pack | Guard | Shadow pattern | xOP type |
|------|-------|---------------|----------|
| `writing` | no-ai-tells | — | resolution |
| `agreement` | agreement-bias | S-01 | resolution |
| `closure` | closure-rush | S-07 | resolution |
| `helpful` | helpful-explosion | S-02 | resolution (artifact scope) |
| `coaching` | coaching-calibration | S-04 | resolution |
| `template` | template-cascade | S-03 | resolution |
| `stance` | stance-calibration | — | evaluation (conversation scope) |

All seven Guards: 95/95 fixtures passing. Determinism and rule coverage confirmed.
Gate validation against blind human labels: **not yet run**.

---

## Adding a Work Pack

1. Write the Guard (`guards/<name>.py`, deterministic, extends `guards/base.Guard`)
2. Write the xOP spec (`xops/<name>.md`, follows `xops/_TEMPLATE.md`)
3. Write fixtures (`tests/fixtures/<name>_fixtures.jsonl`, one per rule minimum)
4. Register in `registry.json`
5. `xop test --pack <name>` → must pass before merge

---

## What this is not

- **Not a validated detector.** The Guards are deterministic and rule-tested. The xOP judgment is
  fail-closed by contract. Neither has been validated against independent human labels.
- **Not the xOP Standard.** The Standard (contract, specification, catalog) lives at
  [awakenfyi/xop](https://github.com/awakenfyi/xop). This repo implements it.
- **Not production-ready.** Alpha. The gate claim requires the pilot to run first.

---

## The family

| Repo | Use it when… | Status |
|---|---|---|
| [xop](https://github.com/awakenfyi/xop) | You want the rules themselves: the standard every tool below is tested against. | alpha |
| [xop-kit](https://github.com/awakenfyi/xop-kit) *(this repo)* | You want to scan an output before it ships: fake "done", reflexive agreement, filler. Zero tokens. | alpha |
| [xhat](https://github.com/awakenfyi/xhat) | You want past sessions scored for claims your AI kept after you told it to drop them. | v0.1 |
| [xop-storm](https://github.com/awakenfyi/xop-storm) | You want one topic turned into a fact-checked briefing from five angles. | skill |
| [lofi-kit](https://github.com/awakenfyi/lofi-kit) | You're building a doc, deck or page and want hierarchy without colour. | design system |
| [hold-release](https://github.com/awakenfyi/hold-release) | You want proof that a rule lets go when told. | evaluation-ready |
| [xop-labs](https://github.com/awakenfyi/xop-labs) | You want the rules still being tried before they are trusted. | designed |
| [lyra](https://github.com/awakenfyi/lyra) | You want the research underneath: the gap between what a model does and what it says. | research code |

*(The same table appears in every family README and on the [profile](https://github.com/awakenfyi).)*

---

*MIT licensed · [awakenfyi/xop](https://github.com/awakenfyi/xop) · Built to be wrongable.*
