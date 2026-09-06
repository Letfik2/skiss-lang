# DEC-GUARANTEE-001 — Trusted `by axiom`

- **Status:** Accepted
- **Date:** 2026-09-06

## Context

Syntax v2 provides `guarantee ... by axiom`, while foundational architecture v5 says guarantees must be established rather than accepted as unchecked assertions. Removing the form would discard an established explicit trust boundary; accepting it silently would obscure risk.

## Decision

Retain `guarantee ... by axiom` as the explicit source form for a trusted programmer assertion. The assertion establishes a compiler-exploitable guarantee without a mechanically checked proof.

## Consequences

Trusted assumptions are visible in source and semantically distinct from proved or inferred guarantees. Validation, audit, diagnostics, policy restrictions, and downstream trust reporting remain open under `OPEN-GUARANTEE-002`; proof syntax remains open under `OPEN-GUARANTEE-001`.

## Evidence

- [syntax v2: Guarantees and Laws](../../archive/syntax_v2.md#guarantees-and-laws)
- [architecture v5: General semantic guarantees and laws](../../archive/foundational_architecture_v5.md#general-semantic-guarantees-and-laws)
- [Owning specification rule](../../specification/09-generics-operations-and-units.md#migrated-src-syn-guarantee-001)

