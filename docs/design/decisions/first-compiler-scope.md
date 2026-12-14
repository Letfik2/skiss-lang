# DEC-SCOPE-001 — Full documented first-compiler baseline

- **Status:** Accepted
- **Date:** 2026-09-06

## Context

Phase 5 requires a first-compiler conformance boundary before capability blockers can be resolved or excluded. The maintained specification contains 39 open items and 21 already-deferred items.

## Decision

The first compiler targets the full documented baseline. Every item currently marked **Open** must be resolved; no documented capability blocker will be excluded from the first implementation to avoid defining its contract.

Items already marked **Deferred** remain deferred during blocker resolution. After all current open blockers are resolved, they will be reviewed together to confirm whether each should remain deferred.

## Consequences

All current Foundational, Chapter, and Capability blocker rows are required Phase 5 work. Their severity is final rather than provisional. Deferred items are not silently promoted, resolved, or excluded; their final disposition remains a separate review step.

## Evidence

- User decision recorded during Phase 5 specification iteration on 2026-09-06.
- [Migration guide: Phase 5](../../migration_guide.md#phase-5--close-implementation-blockers)
- [Open-item registry](../../specification/appendices/open-items.md)

