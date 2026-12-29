# AI-076-PS-154 — Design Document

**Project:** Collections Strategy and Allocation Engine (PS-154)
**Team:** Khushi K. Sheth and Krishna Nair
**Language:** Python 3.10+ (standard library only)
**Status:** Design baseline; business modules and tests are not yet
implemented.
**Sample data status:** sample CSVs/event files and visible expected outputs are
not yet present; canonical contracts are defined here.

---

## 1. Purpose, scope and non-goals

The engine is a deterministic, command-file-driven back end that processes
delinquent loan accounts day by day for a 60-day evaluation horizon. It must
explain every accept/reject decision with a rule ID and produce stable outputs
for bucket movement, PTP status, contact decisions, waiver decisions and
allocation.

**In scope:** account state, DPD aging, bucket mapping, strategy, PTP lifecycle,
contact scheduling/outcomes, settlement waivers and instalment plans, agent
and agency allocation, reports, validation, tests.

**Out of scope:** loan origination, EMI schedule generation, UI, deployment,
interest/penalty accrual, real payment-gateway integration. Delinquency state
and payment/PTP/contact/settlement events are inputs.

---

## 2. Module ownership

| Component | Owner | Scope and rules | Deliverables |
|---|---|---|---|
| **Core delinquency and contact engine** | Khushi K. Sheth | BR-01..BR-18: account/payment model, bucket and aging, payment posting and DPD reset, strategy matrix/escalation, PTP validation/suppression/evaluation/breach handling, contact channel/window/caps/outcome logging | `models.py`, `money.py`, `buckets.py`, `delinquency.py`, `payments.py`, `strategy.py`, `ptp.py`, `contacts.py`, planned unit tests and design documentation |
| **Recovery, allocation and delivery** | Krishna Nair | BR-19..BR-32: settlement waiver matrix/waterfall/plans, agent allocation/capacity/stickiness, agency allocation/commission, daily orchestrator and precedence, CSV/command adapters, reports, CLI | `settlements.py`, `allocation.py`, `agencies.py`, `engine.py`, `adapters/`, `reports.py`, `cli.py`, rule tests, sample end-to-end run, final README/video support |

Khushi K. Sheth owns the stateful temporal core: 18 interacting rules with
date boundaries, time zones, rolling windows and state transitions. Krishna
Nair owns the financial decision, allocation and integration layer: 14 rules
with exact money arithmetic, approval authority, capacity/stickiness
constraints and recovery commissioning, plus the adapters, CLI and reports
needed to make the whole pipeline runnable. Each owner writes tests and
documentation for their modules and must be able to maintain them
independently.

**Current completion:** Design baseline only. Core engine modules and tests
(BR-01..BR-18) are not yet implemented, and the recovery, allocation and
delivery scope (BR-19..BR-32) is not started. The package is intentionally not
presented as the final application until all modules are integrated.

---

## 3. Glossary

| Term | Meaning in this engine |
|---|---|
| Account | A delinquent loan identified by `account_id`, with product, secured flag, balances, EMI, DPD, risk score, timezone and contact details. |
| DPD | Days past due, an integer ≥ 0. It ages by calendar days and is reset to 0 when all overdue amount is cleared. |
| Bucket | Derived from DPD: CURRENT (0), X (1–30), B1 (31–60), B2 (61–90), NPA (91–180), WO (>180). |
| Total dues | `outstanding_principal + outstanding_interest + outstanding_charges`, in integer paise. |
| Overdue amount | Unpaid overdue installment value in paise. A payment covering it clears the account's delinquency. |
| EMI | Contractual installment amount in paise; used as the first PTP benchmark. |
| PTP | Promise-to-pay: account, creation date, due date, promised amount, status OPEN/KEPT/BROKEN. |
| Kept PTP | Cumulative payments from creation through due date + 1 reach the promised amount. |
| Broken PTP | Valid promise not fully paid by the end of due date + 1; `broken_on = due_date + 1`. |
| Contact suppression | No outbound contact from PTP creation through its due date, inclusive, for a valid non-broken promise. |
| Strategy escalation | One level increase on the eligible internal strategy ladder for 15 days after a second breach in a 30-day window, capped at the highest internal level (never assigns AGENCY). |
| Waiver | Reduction in total dues granted through a settlement, measured as `(total dues − settlement amount) / total dues`. |
| Delegation matrix | Highest waiver percentage each approval level may grant (collector, team leader, collections head, credit committee). |
| Agent capacity | Maximum accounts held by one internal agent: 120 tele-calling, 40 field. |
| Stickiness | An account remains with its agent for at least 30 days unless its bucket changes. |
| Agency | External collection partner for WO accounts, capped at 500 accounts, paid commission on recovery. |
| Business date | The date of the daily engine run; all phase decisions use this date. |
| Local date/time | Wall-clock date/time in the account's IANA timezone (e.g. `Asia/Kolkata`). |
| Paise | Integer minor currency unit (₹1 = 100 paise); no floating point is used for money. |

---

## 4. Architecture and class model

The design is a set of pure in-memory domain services with immutable value
objects for decisions and explicit state only where a ledger is required
(accounts, PTPs, contact attempts). Adapters in the delivery layer translate
files into these objects; reports translate objects back to rows.

```mermaid
classDiagram
    class Account {
        +str account_id
        +bool secured
        +int outstanding_principal
        +int outstanding_interest
        +int outstanding_charges
        +int overdue_amount
        +int emi_amount
        +int dpd
        +int risk_score
        +str timezone
        +date dpd_as_of
        +Strategy strategy
        +date ptp_blocked_until
        +date strategy_boost_until
        +total_dues() int
        +bucket() Bucket
    }
    class Payment {
        <<immutable>>
        +str payment_id
        +str account_id
        +int amount
        +date paid_on
    }
    class PromiseToPay {
        +str ptp_id
        +str account_id
        +date created_on
        +date due_date
        +int amount
        +PTPStatus status
        +date kept_on
        +date broken_on
    }
    class ContactRecord {
        +str attempt_id
        +ContactChannel channel
        +datetime requested_at
        +ContactStatus status
        +str rule_id
        +str outcome
    }
    class PaymentPoster {
        +post(account, payment, business_date) PaymentResult
    }
    class DelinquencyService {
        +roll_day(account, business_date) DayRollResult
    }
    class PTPManager {
        +request(account, ptp_id, created_on, due_date, amount) PTPDecision
        +evaluate_day(account, as_of) list~PTPTransition~
        +blocks_contact(account_id, as_of) bool
        +broken_in_window(account_id, window_end, days) int
    }
    class StrategyService {
        +assign(account, business_date) StrategyAssignment
    }
    class ContactManager {
        +evaluate(account, request) ContactDecision
        +log_outcome(account, attempt_id, outcome) ContactRecord
        +history(account_id) tuple~ContactRecord~
    }
    Account "1" o-- "*" Payment : posted payments
    PTPManager "1" o-- "*" PromiseToPay : ledger
    PromiseToPay ..> Account : account_id
    ContactManager "1" o-- "*" ContactRecord : ledger
    ContactRecord ..> Account : account_id
    PaymentPoster ..> Account
    DelinquencyService ..> Account
    StrategyService ..> Account
    ContactManager ..> PTPManager : suppression check
```

The recovery, allocation and delivery layer adds `SettlementService`,
`AllocationService`, `AgencyService`, `Engine`, adapters and report writers
around these services. The orchestrator must call the existing services; it
must not duplicate bucket, PTP or contact logic.

---

## 5. State diagrams

### 5.1 Account bucket and strategy state (main entity)

```mermaid
stateDiagram-v2
    [*] --> Loaded
    state "CURRENT (DPD 0)" as CURRENT
    state "X (1-30)" as X
    state "B1 (31-60)" as B1
    state "B2 (61-90)" as B2
    state "NPA (91-180)" as NPA
    state "WO (>180)" as WO

    Loaded --> CURRENT: loaded DPD 0
    Loaded --> X: loaded DPD 1..30
    Loaded --> B1: loaded DPD 31..60
    Loaded --> B2: loaded DPD 61..90
    Loaded --> NPA: loaded DPD 91..180
    Loaded --> WO: loaded DPD > 180

    X --> B1: daily aging reaches 31
    B1 --> B2: daily aging reaches 61
    B2 --> NPA: daily aging reaches 91
    NPA --> WO: daily aging reaches 181

    X --> CURRENT: payment covers overdue
    B1 --> CURRENT: payment covers overdue
    B2 --> CURRENT: payment covers overdue
    NPA --> CURRENT: payment covers overdue
    WO --> CURRENT: payment covers overdue

    CURRENT --> X: a new overdue arises (future input outside core engine)
```

- Daily aging increments DPD by elapsed calendar days once per business date
  (BR-02). Bucket is always a derived property of DPD (BR-01), so it can never
  be stale.
- Strategy is recomputed after each bucket update. A broken-PTP boost
  (BR-05/BR-10) can raise the strategy one level within the internal ladder
  without changing the bucket; AGENCY is reached only through the WO bucket.
- Payment reset is applied before the day's DPD roll; the payment-day roll is a
  no-op for a regularised account (BR-03).

### 5.2 Promise-to-pay lifecycle

```mermaid
stateDiagram-v2
    [*] --> Rejected: invalid window/amount/blocked
    [*] --> OPEN: valid request
    OPEN --> KEPT: cumulative payments reach amount by due date + 1
    OPEN --> BROKEN: not fully paid at due date + 1
    KEPT --> [*]
    BROKEN --> [*]
    note right of BROKEN
      Breach counted in inclusive 30-date window.
      If window count >= 2:
      strategy boost + PTP block until breach date + 15.
      Block/boost are account-level dates; later
      pre-existing promise breaches may extend them.
    end note
```

Suppression is evaluated independently from status: a valid OPEN or early-KEPT
promise blocks outbound contact on dates `created_on .. due_date`; a BROKEN
promise only exists from `due_date + 1`, when the block has ended.

### 5.3 Settlement lifecycle (planned recovery layer)

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> REJECTED: matrix/eligibility/floor fails
    REQUESTED --> APPROVED: waiver matrix approves
    APPROVED --> ACTIVE: first payment/plan started
    ACTIVE --> COMPLETED: lump sum or all instalments paid
    ACTIVE --> CANCELLED: instalment missed
    APPROVED --> CANCELLED: first instalment missed
    CANCELLED --> [*]: full dues reinstated minus amounts paid
    REJECTED --> [*]
    COMPLETED --> [*]
```

The recovery layer defines the exact transition dates, approval authority
selection and rounding decisions for this diagram.

---

## 6. Daily evaluation order (authoritative precedence)

The brief fixes the order below. The `Engine` in the delivery layer
orchestrates all phases; the core services provide the phase APIs for 1–4 and
6.

```text
For each business_date in ascending order:
  Phase 1  Payments            (PaymentPoster.post)
  Phase 2  DPD / bucket update (DelinquencyService.roll_day; record movement)
  Phase 3  PTP evaluation      (PTPManager.evaluate_day, then PTPManager.request)
  Phase 4  Strategy assignment (StrategyService.assign)
  Phase 5  Allocation          (agent/agency allocation — HOOK, not yet built)
  Phase 6  Contact scheduling  (ContactManager.evaluate/log_outcome; feed sorted requests)
  Phase 7  Reports/persistence
```

| Phase | Why it must be here | Core API / output | Recovery-layer responsibility |
|---|---|---|---|
| 1. Payments | Determines regularisation and funds available for PTPs before any evaluation. | `PaymentResult` with DPD before/after, reset flag, component allocation. | Validate/apply day's payments sorted by `(paid_on, payment_id)`; handle duplicates. |
| 2. DPD/bucket | Aging happens only after payments; bucket must be current before strategy/allocation. | `DayRollResult` with previous/current bucket and aged days. | Record bucket movement for reports; record start and end buckets. |
| 3. PTP evaluation | Broken/kept status drives contact blackout, strategy boost and new-PTP blocking. | `PTPTransition`, `PTPDecision`. | First `evaluate_day` for existing promises, then `request` for that date's new promises, then `evaluate_day` again is a no-op. |
| 4. Strategy | Uses post-payment bucket, secured flag, risk score and active boost. | `StrategyAssignment` with base/assigned strategy and rule IDs. | Persist strategy for report; feed to allocation. |
| 5. Allocation | Must follow bucket/strategy and precede contacts so that accounts moved to agency/internal agents do not receive invalid internal contacts. | Not implemented in core engine. | Implement BR-26..31 and the allocation report. |
| 6. Contacts | Needs final strategy and already-evaluated PTP state; caps depend on earlier accepted attempts. | `ContactDecision`, `ContactRecord`, outcome log. | Sort valid requests chronologically per account, call the contact manager, log outcomes, print contact log. |
| 7. Reports | Reflect all day's final state. | Core ledgers feeding report writers. | Allocation, contact log, bucket movement, PTP and waiver summaries. |

**Sub-order inside Phase 3.** Existing open promises are evaluated first. A
second breach discovered in that evaluation sets the 15-day block immediately,
so a new PTP request on the same day is correctly rejected by BR-11. New valid
PTP requests are then registered and suppress contacts in Phase 6 from their
creation date.

**Settlement placement.** The brief's precedence list does not mention
settlements or waivers. The recovery layer must define and document the exact
point at which settlement requests, approvals and instalment events are applied (for
example as command events adjacent to the day loop), while preserving the six
phases above. Do not silently insert waiver processing between payments and
bucket update. Recommended: process settlement events as their own command
phase with an explicit timestamp/command order, and ensure any payment/dues
change it produces is visible to the next business date's Phase 1 and reported
separately.

**Why waivers apply to charges before principal.** The waiver waterfall is a
recovery-protection rule, not an accounting preference: charges and interest
are unsecured earnings that a lender can forgo first; principal is the
capital it must recover. Applying the settlement amount against the waterfall
in the order charges → interest → principal (BR-22), combined with the 100%
principal-recovery floor unless DPD > 180 (BR-23), prevents a settlement from
being labelled as a small waiver while actually forgiving principal. It also
makes the approval-authority check auditable: the waiver amount and the
component it consumes are unambiguous.

---

## 7. Business-rule register

All 32 rules are registered here. BR-01..BR-18 are the core engine
specification and are not yet implemented. BR-19..BR-32 are normative
requirements for the recovery, allocation and delivery layer; each must have
interpretation choices logged in the decision log and at least one test.

| ID | Business rule | Owner | Status | Test / module |
|---|---|---|---|---|
| BR-01 | Bucket mapping: CURRENT=0; X=1–30; B1=31–60; B2=61–90; NPA=91–180; WO>180; upper bounds inclusive. | Khushi K. Sheth | Planned | `test_delinquency.BucketBoundaryTests`; `buckets.py` |
| BR-02 | Recompute bucket daily from DPD; DPD ages by elapsed calendar days once per business date, first roll sets baseline without aging, same-day roll is idempotent. | Khushi K. Sheth | Planned | `test_delinquency.DailyAgingTests`; `delinquency.py` |
| BR-03 | A payment reduces overdue and outstanding dues; if it covers all overdue, DPD resets to 0 on the payment day; a full reset sets the aging cursor so Phase 2 cannot re-age it that day. Component allocation is charges → interest → principal; overpayment above total dues is rejected atomically; duplicate payment IDs have no second effect. | Khushi K. Sheth | Planned | `test_payments.PaymentPostingTests`; `payments.py` |
| BR-04 | Strategy: X with risk ≥700 → SMS+IVR only; X with risk <700 or B1 → tele-calling; B2 → field visit; NPA → field visit, plus legal notice only if secured (SARFAESI flag); WO → agency; CURRENT → NONE. | Khushi K. Sheth | Planned | `test_strategy.StrategyMatrixTests`; `strategy.py` |
| BR-05 | An active broken-PTP boost escalates one eligible level on the internal ladder: SMS_IVR → TELECALLING → FIELD_VISIT → FIELD_VISIT_AND_LEGAL_NOTICE (secured only); escalation is capped at the highest eligible internal strategy and never assigns AGENCY (AGENCY is assigned only by bucket WO, BR-04/BR-29); CURRENT never escalates. BR-05 is still recorded when a boost is active but capped. | Khushi K. Sheth | Planned | `test_strategy.StrategyEscalationTests`; `strategy.py` |
| BR-06 | PTP is valid only for a delinquent account, with due date 1–7 calendar days after creation and positive integer amount; malformed/duplicate IDs are validation rejects. | Khushi K. Sheth | Planned | `test_ptp.PTPValidationTests`; `ptp.py` |
| BR-07 | PTP amount must be at least the lower of one overdue EMI and 25% of overdue, compared exactly in integer paise (amount ≥ EMI or 4×amount ≥ overdue). | Khushi K. Sheth | Planned | `test_ptp.PTPValidationTests`; `ptp.py` |
| BR-08 | A valid PTP suppresses outbound contact from creation through due date inclusive, across all channels, whether still open or kept early; the day after due date is not suppressed. | Khushi K. Sheth | Planned | `test_ptp.PTPEvaluationTests`, `test_contacts.ContactPTPInterplayTests`; `ptp.py`, `contacts.py` |
| BR-09 | A PTP is KEPT if cumulative payments from creation through due date + 1 reach the promised amount, else BROKEN on due date + 1; DPD aging is never frozen; a broken promise never flips back. | Khushi K. Sheth | Planned | `test_ptp.PTPEvaluationTests`; `ptp.py` |
| BR-10 | Two broken PTPs in an inclusive 30-calendar-date window trigger one-level strategy boost and blocking of new PTPs for 15 days; trigger date is breach date, allowed again on breach + 15; a later breach within a 30-day window extends both deadlines to at least breach + 15. | Khushi K. Sheth | Planned | `test_ptp.PTPBreachEscalationTests`; `ptp.py` |
| BR-11 | While the PTP block is active, new PTP requests are rejected with BR-11; date-window invalidity BR-06 is checked before block BR-11, which is checked before amount BR-07. | Khushi K. Sheth | Planned | `test_ptp.PTPBreachEscalationTests`; `ptp.py` |
| BR-12 | A contact attempt's channel must be allowed by the account's assigned strategy; otherwise REJECTED with BR-12. AGENCY and NONE allow no internal channels. | Khushi K. Sheth | Planned | `test_contacts.ContactStrategyAndWindowTests`; `contacts.py` |
| BR-13 | Calls are allowed only in the account-local half-open window `[08:00:00, 19:00:00)`; 19:00:00 is rejected with BR-13. Other channels have no time-of-day window. | Khushi K. Sheth | Planned | `test_contacts.ContactStrategyAndWindowTests`; `contacts.py` |
| BR-14 | At most 3 ACCEPTED call attempts per account per local calendar day; next is rejected with BR-14. | Khushi K. Sheth | Planned | `test_contacts.ContactFrequencyCapTests`; `contacts.py` |
| BR-15 | At most 10 ACCEPTED call attempts per account per local ISO week (Monday–Sunday); 11th is rejected with BR-15. | Khushi K. Sheth | Planned | `test_contacts.ContactFrequencyCapTests`; `contacts.py` |
| BR-16 | At most 1 ACCEPTED field visit per account in any 3 consecutive local calendar dates; next allowed on the third day after the last accepted visit; violation is BR-16. | Khushi K. Sheth | Planned | `test_contacts.ContactFrequencyCapTests`; `contacts.py` |
| BR-17 | No outbound contact of any channel on a suppressed PTP date; rejected with BR-17. | Khushi K. Sheth | Planned | `test_contacts.ContactPTPInterplayTests`; `contacts.py` |
| BR-18 | Rejected attempts never consume a daily, weekly, field-spacing or PTP-block quota; only ACCEPTED records count. | Khushi K. Sheth | Planned | `test_contacts.ContactFrequencyCapTests`, `test_contacts.ContactPTPInterplayTests`; `contacts.py` |
| BR-19 | Settlement waiver % = (total dues − settlement amount) / total dues, computed from dues at request time. | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-20 | Principal waiver is allowed only when DPD bucket is NPA or WO. | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-21 | Delegation matrix: collector up to 10% (charges only); team leader up to 25%; collections head up to 50%; credit committee above 50%. | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-22 | Waiver order: waive charges first, then interest, then principal. | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-23 | A settlement must recover 100% of principal unless DPD > 180 (WO). | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-24 | Settlement payment terms: lump sum within 30 days, or up to 3 instalments within 90 days. | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-25 | Missing an instalment cancels the settlement and reinstates full dues minus amounts already paid. | Krishna Nair | Pending | Tests to be added; `settlements.py` |
| BR-26 | Allocate by bucket priority NPA > B2 > B1 > X, then outstanding amount descending within priority. | Krishna Nair | Pending | Tests to be added; `allocation.py` |
| BR-27 | Agent capacity: 120 accounts for tele-calling, 40 for field; never exceed; an account at exactly capacity cannot receive a reallocation. | Krishna Nair | Pending | Tests to be added; `allocation.py` |
| BR-28 | An account stays with the same agent for at least 30 days unless its bucket changes; only then may it be reallocated earlier. | Krishna Nair | Pending | Tests to be added; `allocation.py` |
| BR-29 | WO accounts are allocated to external agencies; each agency is capped at 500 accounts. | Krishna Nair | Pending | Tests to be added; `agencies.py` |
| BR-30 | Agency commission: 8% of recovery for accounts at DPD 181–365; 12% beyond 365 DPD. | Krishna Nair | Pending | Tests to be added; `agencies.py` |
| BR-31 | A recovery within 2 days of allocation earns no agency commission. | Krishna Nair | Pending | Tests to be added; `agencies.py` |
| BR-32 | Daily precedence is payments → DPD/bucket update → PTP evaluation → strategy assignment → allocation → contact scheduling under caps; reports follow. | Krishna Nair | Pending | End-to-end orchestrator tests; `engine.py` |

**Core rejected-decision rule IDs.** `VALIDATION` is used only for
malformed input (missing ID, naive timestamp, duplicate ID, out-of-order
contact, wrong account). All business rejections carry BR IDs. Payment
rejections carry BR-03; PTP rejections BR-06/07/11; contact rejections
BR-12..17; accepted decisions have `rule_id = null`.

---

## 8. Edge-case register

| Edge case | Required/explicit outcome | Owner | Status |
|---|---|---|---|
| DPD exactly 30 | Bucket X (not B1). | Khushi K. Sheth | Planned — `BucketBoundaryTests` |
| DPD exactly 60 | Bucket B1 (not B2). | Khushi K. Sheth | Planned — `BucketBoundaryTests` |
| DPD exactly 90 | Bucket B2 (not NPA). | Khushi K. Sheth | Planned — `BucketBoundaryTests` |
| DPD exactly 180 | Bucket NPA (not WO); WO starts at 181. | Khushi K. Sheth | Planned — `BucketBoundaryTests` |
| Call attempt at 19:00:00 local | REJECTED BR-13; 18:59:59 accepted; 08:00:00 accepted; 07:59:59 rejected. | Khushi K. Sheth | Planned — `test_call_window_boundaries_local_time` |
| 11th call attempt in a week | 10 accepted calls allowed; 11th REJECTED BR-15 even if daily count < 3; Sunday same ISO week still rejected; Monday resets. | Khushi K. Sheth | Planned — `test_tenth_call_allowed_and_eleventh_in_iso_week_rejected` |
| PTP amount exactly 25% of overdue | Accepted when 25% is the lower benchmark; one paisa below rejected BR-07; fractional threshold uses exact comparison (1001 → 251 accepted, 250 rejected). | Khushi K. Sheth | Planned — `PTPValidationTests` |
| Second broken PTP on day 30 of window | Two breaches 29 days apart (30 inclusive dates) trigger boost/block; same pair 30 days apart does not. Trigger blocks D..D+14 and allows D+15. | Khushi K. Sheth | Planned — `PTPBreachEscalationTests` |
| Waiver exactly 25% requested by team leader | Within team leader authority (inclusive 25%); must still pass principal/floor checks and cannot use charges-only collector authority for principal. Exact approval/rounding outcome belongs to the recovery layer. | Krishna Nair | Pending — test to be added |
| Agent at exactly 120 accounts when reallocation arrives | Cannot receive another account; no existing account is evicted silently; report the account as unallocated/pending or assign by the documented priority rules. The recovery layer must define this deterministically. | Krishna Nair | Pending — test to be added |
| Full payment on day of processing | DPD resets to 0; Phase 2 same-day roll does not re-age it; bucket CURRENT, strategy NONE. | Khushi K. Sheth | Planned — `test_full_overdue_payment_resets_dpd_and_keeps_it_current` |
| Partial payment then DPD roll | Overdue reduced, DPD unchanged by payment, then ages +1 in Phase 2; crossing 30 moves X→B1. | Khushi K. Sheth | Planned — `test_partial_payment_reduces_overdue_but_keeps_dpd` |
| Payment above overdue but below total dues | Regularises account and excess is advance against outstanding components. | Khushi K. Sheth | Planned — `test_payment_above_overdue_is_advance_and_still_resets` |
| Payment above total dues / duplicate payment ID | Whole payment rejected BR-03 atomically / duplicate has no second effect. | Khushi K. Sheth | Planned — `test_payments.PaymentPostingTests` |
| PTP paid exactly on due date + 1 | KEPT (deadline inclusive). Payment after deadline cannot revive if evaluation was skipped. | Khushi K. Sheth | Planned — `PTPEvaluationTests` |
| PTP due-date contact | Blocked BR-17 while promise is open; on due + 1 after evaluation marks BROKEN, contacts are allowed. | Khushi K. Sheth | Planned — `ContactPTPInterplayTests` |
| Kept PTP early | Still suppresses contact through due date (BR-08); no block on due + 1. | Khushi K. Sheth | Planned — `test_kept_early_promise_still_blocks_until_due_date` |
| PTP on current account / invalid PTP | Rejected BR-06; invalid promises never suppress contact. | Khushi K. Sheth | Planned — `PTPValidationTests`, `test_invalid_ptp_does_not_block_contact` |
| New PTP during 15-day block | Rejected BR-11 on trigger day through D+14; accepted on D+15. | Khushi K. Sheth | Planned — `test_second_breach_blocks_new_ptp_for_15_days_and_allows_on_day_15` |
| Contact violates multiple rules | Deterministic precedence: VALIDATION → BR-12 channel → BR-13 window → BR-17 PTP block → BR-14 daily → BR-15 weekly → BR-16 field spacing. | Khushi K. Sheth | Planned — `test_rejection_precedence_strategy_then_window_then_ptp_then_caps` |
| Contact requests arrive out of chronological order | Rejected `VALIDATION` (`OUT_OF_ORDER`) and do not consume caps; orchestrator must sort by absolute instant per account. | Khushi K. Sheth | Planned — `test_out_of_order_attempt_rejected_and_not_counted` |
| DPD 0 account on later days | Remains CURRENT; no automatic re-delinquency without a new overdue input event (loan schedule is out of scope). | Khushi K. Sheth | Planned — `test_current_account_does_not_age_and_stays_current` |

---

## 9. Validation strategy

1. **Fail fast on malformed domain objects** (exceptions): `Account` and
   `Payment` validate fields in `__post_init__`; services reject non-date
   arguments; `ValidationError` subclasses `DomainError` and `ValueError`.
2. **Return explicit business rejections** rather than raising for expected
   business failures: invalid PTP (BR-06/07/11), rejected contact
   (BR-12..17), rejected payment (BR-03), with reasons and rule IDs.
3. **Deterministic tie-breaks:** IDs for payments and contacts; PTPs ordered by
   `(due_date, ptp_id)` for evaluation; accounts processed by stable account ID
   in adapters; contacts per account in non-decreasing absolute timestamp.
4. **No wall-clock or timezone-default dependence:** all dates/timestamps are
   supplied; naive timestamps are rejected; timezone comes from the account's
   IANA zone.
5. **Idempotency:** duplicate payment IDs, duplicate PTP IDs and duplicate
   contact attempt IDs cannot create a second effect; same-date DPD roll is a
   no-op; PTP evaluation is idempotent.
6. **Invariants after mutation:** money remains non-negative; overdue never
   exceeds total dues; DPD 0 iff overdue 0 for loaded accounts; a full reset
   leaves DPD 0. The recovery layer must preserve these when applying waivers,
   reinstatements and settlements and must add tests for its invariants.
7. **Validation coverage for the recovery layer:** missing/unknown account, duplicate
   settlement/agent/agency IDs, negative/zero settlement or payment amounts,
   settlement amount above dues, waiver % negative/over 100, invalid
   instalment count or horizon, DPD below 0, allocation to a non-WO agency
   account, allocation over capacity, unknown bucket, inconsistent
   allocation dates. Every rejected row must appear in output with a reason,
   not be silently dropped.

---

## 10. Canonical input contracts (core engine slices)

The real sample file headers are not available yet; adapters map them into
these fields. All amounts are parsed from rupee decimal strings to integer
paise with `parse_paise` (floats are not accepted).

| Input | Required fields | Notes |
|---|---|---|
| Account | `account_id, product, secured, outstanding_principal, outstanding_interest, outstanding_charges, overdue_amount, emi_amount, dpd, risk_score, timezone` | Optional: `phone, email, address`. Initial `dpd_as_of` is the load/business date so DPD is not aged on day 1. `secured` is a boolean. |
| Payment | `payment_id, account_id, amount, paid_on` | `paid_on` is an ISO date; must not be after the processing business date. |
| PTP request | `ptp_id, account_id, created_on, due_date, amount` | `due_date − created_on` is 1..7 days; amount benchmark uses account's current `emi_amount` and `overdue_amount` at request time. |
| Contact attempt | `attempt_id, account_id, channel, requested_at` | `requested_at` is ISO-8601 with offset or `Z`; optional `outcome` for accepted attempts. Channels: `SMS, IVR, CALL, FIELD_VISIT, LEGAL_NOTICE`. |

The adapter's output order for contacts must be chronological per account.
The full event/command file format, settlement and allocation schemas belong
to the adapter layer and must be documented after the sample is received.

---

## 11. Test suite

- Framework: Python standard library `unittest` (zero third-party dependencies).
- Command: `make test` or
  `PYTHONPATH=src python3 -m unittest discover -s tests -p 'test_*.py' -v`.
- Current count: **0 tests**; only the design baseline and package scaffold are
  present.
- Coverage plan: core rules BR-01..BR-18 receive positive, negative and
  boundary tests as their modules are implemented; edge cases in Section 8 are
  assigned named tests.
- Tests use only fixed dates and in-memory objects; no current-time calls, no
  file system or network, so results are deterministic.
- Recovery-layer obligation: at least one test per BR-19..BR-32, all listed edge
  cases, adapter validation tests and one 60-day fixture-style end-to-end run;
  keep the core tests unchanged.

---

## 12. Open decisions for recovery and allocation and optional stretch goals

The recovery and allocation layer must decide, implement, test and log:

1. Settlement request timing relative to the six daily phases; approval level
   selection when multiple levels are sufficient (expected: lowest authority
   that can approve); rounding of waiver percentages and settlement amounts;
   whether total dues include all components and whether payments in the same
   day count.
2. What happens to DPD/strategy/allocation when a settlement is approved,
   completed or cancelled; the brief specifies only reinstatement of dues.
3. Allocation type fit: how a B2/NPA account maps to tele vs field agent
   capacity, whether cross-trained agents exist, tie-breaks for equal
   outstanding, what happens when capacity is exhausted, and whether sticky
   ownership overrides a bucket-priority reshuffle.
4. Agency allocation rule among agencies (round-robin/priority/least-loaded),
   definition of "recovery" and "within 2 days" (date vs 48 hours), commission
   rounding, and whether commission is clawed back on cancellation.
5. Exact report formats and column ordering from the shared expected outputs.

Stretch goals (only after all required rules and tests pass): deterministic
champion-challenger strategy split and roll-rate forecasting by bucket. These
are not part of the core engine implementation.

---

## 13. Module ownership summary

| Module/path | Owner | Responsibility |
|---|---|---|
| `money.py`, `enums.py`, `models.py`, `errors.py` | Khushi K. Sheth | Account/payment invariants, paise arithmetic |
| `buckets.py`, `delinquency.py` | Khushi K. Sheth | BR-01, BR-02 |
| `payments.py` | Khushi K. Sheth | BR-03 |
| `strategy.py` | Khushi K. Sheth | BR-04, BR-05 |
| `ptp.py` | Khushi K. Sheth | BR-06..BR-11 |
| `contacts.py` | Khushi K. Sheth | BR-12..BR-18 |
| `settlements.py` | Krishna Nair | BR-19..BR-25 |
| `allocation.py`, `agencies.py` | Krishna Nair | BR-26..BR-31 |
| `engine.py`, `adapters/`, `reports.py`, `cli.py` | Krishna Nair | BR-32, integration, outputs |
| `tests/test_delinquency.py`, `test_payments.py`, `test_strategy.py`, `test_ptp.py`, `test_contacts.py` | Khushi K. Sheth | Core rule tests |
| Recovery tests (to be added) | Krishna Nair | Recovery rule and end-to-end tests |
| `README.md`, `docs/design.md`, `docs/decision-log.md` | Khushi K. Sheth and Krishna Nair | Kept updated as modules and decisions are added |
