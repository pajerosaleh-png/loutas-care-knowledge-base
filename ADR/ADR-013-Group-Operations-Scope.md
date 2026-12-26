# ADR-013-Group-Operations-Scope.md

**Document ID:** ADR-013  
**Document Classification:** Architecture Decision Record  
**Owner:** Chief Software Architect  
**Status:** Accepted (Product Owner, 2026-12-26)  
**Version:** 1.0  
**Created:** 2026-12-26  
**Last Updated:** 2026-12-26  
**Next Review:** before phase 1  
**Approval Authority:** Product Owner

---

# ADR-013 — Group Operations: Lab Cases, Chairs, Cash, Commissions and the Group Dashboard

---

# Status

**Accepted** on 2026-12-26 (Knowledge Base PR #18). It sets the scope and the rules below. It does **not** approve any phase: each phase, each database change and each merge needs its own explicit approval.

| Phase | Risk | Content | State |
|---|---|---|---|
| 0 | Low | Two analytics figures: collection rate, planned treatment not done | **Implemented** on `main` (backend `748103e`, frontend `71a13bb`, 2026-12-26) |
| 1 | Medium | The clinician who performed the work, on each charge (`VisitCharge.performedById`, `performedByName`) | In review (pull requests open; migration `20261226190000_charge_performer` not applied) |
| 2 | Medium | Dental lab cases | Planned — stages to be confirmed by a dentist |
| 3 | Medium | Materials per procedure; transfers between branches | Planned |
| 4 | High | Discounts with approval, deposits, cashier sessions | Planned |
| 5 | High | Chairs, duration per service, buffer, several shifts a day | Planned |
| 6 | High | Commissions (needs phases 1, 2 and 4) | Planned |
| 7 | — | Group dashboard; leads and automatic recall | Future Vision |

Nothing in this document may be read as saying that a Planned item exists in code.

---

# Context

A blueprint for a dental group (6 centres, 24–30 chairs, doctor shifts of 3–4 hours, one central management) was compared with the code on 2026-12-26. The Dental module covers the clinical part. The gaps are operational, and most of them are not specific to dentistry.

Earlier direction limited Dental to a clinical module, "not an uncontrolled Dental Practice Management System". This ADR extends the scope in a controlled way instead of removing that guard.

---

# Decision

## 1. One platform

HIS, ERP and CRM functions are modules of LOUTAS Care, on one database and one patient record. They are not separate products joined by interfaces.

## 2. Ownership

| Function | Owner | Reuses |
|---|---|---|
| Dental lab cases | Dental module | `DentalPlanItem`, audit. **Not** `ServiceOrder` type `lab`, which is the medical laboratory |
| Performer, discounts, deposits, cashier sessions | Core Billing | `VisitCharge`, `Invoice`, `Payment`, `BillingConfig`, FR-BILL-003, FR-BILL-006 |
| Chairs, durations, buffer, shifts | Core Scheduling | `SchedulingPolicy`, `conflictDetectionService`, `User.workingHours` |
| Materials per procedure | Core Inventory | The inventory service, the only writer of stock |
| Commissions | Core Billing / Payroll | `PayrollEntry` |
| Leads, recall | Core | `BookingRequest`, `FollowUp` |

Core functions never name a specialty. The Dental module supplies its data through a provider, as for billables and visit summaries.

## 3. Optional per clinic

Each function is off until a clinic switches it on. A clinic that does not use it sees no change.

## 4. Decisions that stay in force

- Planning or performing treatment never bills. Only the explicit "Add to invoice" does (ADR-011, decision 7).
- Clinical writing needs a licensed clinician and an open visit.
- Financial records are append-only; corrections are new rows.
- No new permission model. A single new permission may be proposed in its phase when no existing one fits.

## 5. Money rules

- **Commission base, per charge line** = money collected for the line, after refunds − lab cost of the line. Commission = base × the clinician's rate.
- A discount is **not** subtracted again: collected money is already after the discount. (The blueprint subtracts it twice.)
- A refund after a statement was settled becomes a negative line in the next statement. A settled statement is never edited.
- A deposit is a patient balance, not revenue, until it is used on an invoice.
- The person who collects cash does not approve the closing of that session.

## 6. Phase 0 figures

Returned by `GET /analytics/summary`, only to holders of `billing:read` and only for their branches. No database change.

| Figure | Definition |
|---|---|
| `kpis.collection` | Of the bills **issued in the period**, the share collected so far. Excludes draft and void bills, and open bills of cancelled or no-show appointments. Billed − collected = the outstanding figure of the same period. It differs from "Collected", which counts money by the day it moved |
| `kpis.pendingTreatment` | Plan items planned or in progress, **as of now**, at the estimate taken when planned. Items without a price are counted, not valued. Null when no enabled module keeps a plan. An estimate is not money owed |

## 7. Performer of a charge (phase 1)

`performedById` / `performedByName` name who did the work; `orderedById` stays the member who added the line. Never guessed, never part of a total.

| Line | Performer |
|---|---|
| Dental treatment | The clinician who marked the plan item done |
| Endoscopy procedure | The case's endoscopist, at billing or when the report is signed. Sedation: nobody |
| Consultation, booked service | The visit's doctor, from Start Visit; follows a reassignment |
| Added at the desk | The clinic doctor chosen, or nobody |
| Product | Nobody |
| Quantity changed | Same as the line it replaces |

---

# Open decisions

| # | Decision | Recommendation | Needed before |
|---|---|---|---|
| 1 | Fitting booked before the lab case is ready | Warn; allow with a recorded reason | Phase 2 |
| 2 | Who updates a lab case | One new permission; cost shown to billing staff only | Phase 2 |
| 3 | Discount ceiling and approver | Set per clinic; a manager approves above it | Phase 4 |
| 4 | Sharing a part payment across lines | In proportion to the lines | Phase 6 |
| 5 | Commission rate | Per clinician, optionally per service | Phase 6 |

---

# Alternatives considered

| Alternative | Why rejected |
|---|---|
| Separate HIS, ERP and CRM joined by interfaces | Synchronisation errors, several patient records, no benefit for a platform we own |
| Everything inside the Dental module | Chairs, cash and commissions serve every specialty; it would duplicate Core |
| Automatic invoice when a session ends | Contradicts ADR-011, decision 7 |

---

# Consequences

**Positive**

- Dental groups are served without a second product, and other specialties gain the same functions.
- Low-risk value comes first; the money and booking changes come later and separately.

**Negative / to manage**

- Phases 1–6 need reviewed, additive migrations, each applied only after separate approval.
- Charges created before phase 1 have no performer and cannot be split automatically for commissions.
- Real durations will refuse bookings accepted today: normal booking blocks only the exact same start time.
- Patients' WhatsApp consent covers appointments only. Campaigns need a separate consent.

---

# Out of scope

Insurance claims, offline operation, sign-in for external laboratories, automatic invoicing, periodontal charting (separate clinical item, ADR-011).

---

# Related documents

- `ADR-011-Multi-Specialty-Architecture.md`
- `ADR-004-Authorization-RBAC.md`
- `ADR-008-Audit-Logging-Architecture.md`
- `05-Functional-Requirements/Modules/06-Billing.md` (FR-BILL-003, FR-BILL-006)
- `03-Business-Domains/ Appointment/Chapters/09-Scheduling-Model.md`
