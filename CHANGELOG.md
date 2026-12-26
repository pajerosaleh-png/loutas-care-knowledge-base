# Changelog

All notable changes to the LOUTAS Care Knowledge Base are documented here.
The LOUTAS AI Engineering Framework (LAEF) follows the two-level versioning model defined in LAEF-006.

## 2026-12-26

- ADR-013 v1.0 (accepted) — Group operations: scope extension for dental groups, module ownership, money rules and phases. Phase 0 implemented; phase 1 (performer of a charge) in review.

## 2026-11-06

- ADR-011 — Gates 5–9 implemented on `main` (odontogram, examination, treatment plan with explicit “Add to invoice”, imaging links on Core radiology and files, security and audit hardening). Image bytes still wait for storage in Egypt (D4). Clinical review by a dentist is the next step (decision 8).
- Security — audit rows written without `clinicId` (most Core actions) now reach the clinic's audit trail: stamped at write from the actor's clinic, older rows read by actor; nothing rewritten.

## Repository — 2026-10-11

### Changed
- ADR-011 v1.1 — Gate 1 is on `main` of `loutascare-backend` (commit `6b13ac2`) and verified on the development database; the schema was applied by Prisma migration `20261010_specialty_registry_gate1`, not `prisma db push`; the registry was initialised by a specialty-only run.
- Registry/API_REGISTRY.md v1.2 — Gate 1 endpoints now recorded as on `main`.
- ADR-011 v1.2 — adds a proposed (not approved) schema-change policy: reviewed Prisma migrations for future changes and a separate baseline task before Gate 5. No baseline migration exists; none was created or applied.

## Repository — 2026-10-09

### Added
- ADR-011 Multi-Specialty Architecture — specialty registry, clinic specialties, primary specialty, Core EMR vs General Practice, configurable-by-specialty EMR. Records the Gate 1 implementation and labels Gates 2–9 as planned.

### Changed
- Registry/API_REGISTRY.md v1.1 — first entries: the three Gate 1 Specialty Registry endpoints; later-gate endpoints listed as planned only.
- ADR/README.md — ADR-011 added to the index.

## Repository — 2026-07-31

### Added
- LICENSE — Proprietary, All Rights Reserved. Repository-level legal file; does **not** modify the LAEF v1.3 framework baseline or any LAEF document.

## LAEF v1.3 — 2026-07-31

**Phase 4 — Governance (complete). Governance baseline.**

### Added
- LAEF-022 Governance Detail Design Specification (Phase 4 scope map).
- Five detailed governance documents: LAEF-023 Decision-Rights & Authority Matrix, LAEF-024 Approval Gates Specification, LAEF-025 Exception Handling Procedure, LAEF-026 Audit & Traceability Specification, LAEF-027 Compliance Verification Procedure.

### Notes
- **Frozen 2026-07-31** as the permanent engineering baseline; future change only via approved ADR and a new release (v1.4+).
- Additive and backward-compatible; no v1.0–v1.2 document was changed.
- Each Phase 4 document expands exactly one LAEF-005 section under the LAEF-022 anti-duplication rules; LAEF-005 remains the authoritative overview.

## LAEF v1.2 — 2026-07-30

**Phase 3 — Core Engines (complete). Official stable baseline.**

### Added
- LAEF-013 Engine-Set Design Specification (engine architecture overview).
- Eight engine specifications: LAEF-014 Context, LAEF-015 Knowledge, LAEF-016 Task (cross-cutting), LAEF-017 Decision, LAEF-018 Workflow, LAEF-019 Agent, LAEF-020 Quality, LAEF-021 Learning.
- ADR-011 — Business Workflow Source of Truth (Workflow Engine engineering-only; Knowledge Engine reads the planned 17-Business-Workflows).

### Notes
- Additive and backward-compatible; no v1.0 or v1.1 document was changed.
- Engines reuse the Phase 2 layer contracts as their interfaces; no invariant, contract, or scope boundary altered.

## LAEF v1.1 — 2026-07-30

**Phase 2 — Framework Architecture (complete).**

### Added
- LAEF-008 Layer Architecture Foundations & Design Principles (architectural constitution).
- Tier architecture: LAEF-009 Foundation, LAEF-010 Knowledge & Context, LAEF-011 Execution, LAEF-012 Assurance & Evolution.

### Notes
- Additive and backward-compatible.

## LAEF v1.0 — 2026-07-30

**Phase 1 — Framework Foundation (complete).**

### Added
- New area 16-AI-Engineering-Framework with README-LAEF and LAEF-001 through LAEF-007.

### Changed
- Namespace migration of the LAEF documents from the 11-AI area to 16-AI-Engineering-Framework (LAEF- prefix), resolving a collision with the existing Artificial Intelligence Repository. The 11-AI area was left unchanged.
