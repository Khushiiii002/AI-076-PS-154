# AI-076-PS-154 — Collections Strategy and Allocation Engine

Back-end engine for a lender's collections team: daily DPD buckets, collection
strategy, promises-to-pay (PTP), contact governance, settlement waivers, agent
and agency allocation, and reports. Command-file driven; no UI.

**Implementation language:** Python 3.10+ (standard library only; no runtime
dependencies).

## Team and scope

| Member | Scope |
|---|---|
| Khushi K. Sheth | Core delinquency and contact engine — BR-01..BR-18 |
| Krishna Nair | Recovery, allocation and delivery — BR-19..BR-32 |

## Current implementation

The repository currently contains the design baseline and project scaffold:

- `docs/design.md` — glossary, architecture, class and state diagrams, all 32
  business rules with owners, edge-case register, daily precedence, validation
  strategy and canonical input contracts.
- `docs/decision-log.md` — D-01..D-20 one-line decisions with reasons.
- `src/collections_engine/__init__.py` — package placeholder.
- `README.md`, `Makefile`, `pyproject.toml`, `.gitignore`.

Business modules and tests are not included yet. The design document is the
authoritative specification for the implementation.

## Verify the scaffold

```bash
make test
```

Expected output: a message that this baseline contains design and scaffold
only and that core modules and tests are added with the implementation.

## Planned module layout

```text
src/collections_engine/
├── __init__.py
├── enums.py                  # buckets, strategies, channels, statuses
├── errors.py                 # ValidationError / DomainError
├── money.py                  # integer-paise parsing/formatting
├── models.py                 # Account, Payment + invariants
├── buckets.py                # BR-01 bucket boundaries
├── delinquency.py            # BR-02 daily aging / bucket roll
├── payments.py               # BR-03 payment posting and DPD reset
├── strategy.py               # BR-04/05 strategy matrix and escalation
├── ptp.py                    # BR-06..11 promise validation and lifecycle
├── contacts.py               # BR-12..18 scheduling, caps, outcomes
├── settlements.py            # BR-19..25 waiver and settlement rules
├── allocation.py             # BR-26..28 agent allocation
├── agencies.py               # BR-29..31 agency allocation and commission
├── engine.py                 # BR-32 daily orchestration
├── adapters/                 # input/command-file mapping and validation
├── reports.py                # allocation, contact, movement, PTP and waiver reports
└── cli.py                    # command-line entry point
tests/
├── support.py
├── test_delinquency.py
├── test_payments.py
├── test_strategy.py
├── test_ptp.py
├── test_contacts.py
├── test_settlements.py
├── test_allocation.py
├── test_agencies.py
├── test_engine.py
└── test_adapters.py
```

## Rule ownership

| Area | Rules | Owner |
|---|---|---|
| Bucket mapping, daily aging, payments, strategy | BR-01..BR-05 | Khushi K. Sheth |
| PTP lifecycle and contact governance | BR-06..BR-18 | Khushi K. Sheth |
| Settlements, waivers and instalment plans | BR-19..BR-25 | Krishna Nair |
| Agent allocation and agency management | BR-26..BR-31 | Krishna Nair |
| Daily orchestration, adapters, reports and CLI | BR-32 | Krishna Nair |

## Key documents

- [`docs/design.md`](docs/design.md) — glossary, class/state diagrams, 32-rule
  BR register with owners, edge-case register, validation rules, canonical
  inputs and module ownership.
- [`docs/decision-log.md`](docs/decision-log.md) — 20 one-line decisions with
  reasons.
