# DEC-GUARANTEE-001 — Trusted `by axiom`

- **Status:** Accepted
- **Date:** 2026-09-06

## Context

Syntax v2 provides `guarantee ... by axiom`, while foundational architecture v5 says guarantees must be established rather than accepted as unchecked assertions. Removing the form would discard an established explicit trust boundary; accepting it silently would obscure risk.

## Decision

Retain `guarantee ... by axiom` as the explicit source form for a trusted programmer assertion over the closed compiler-owned guarantee vocabulary. The assertion establishes its exact compiler-exploitable guarantee without a mechanically checked proof.

`by axiom` is a compile error by default. Explicit project-level opt-in permits it and requires a warning for every accepted occurrence. Provenance remains tagged through guarantees derived from or exported using the axiom, and tooling must report accepted axioms plus reliance chains. Axioms cannot establish structural validity facts such as type identity, initialization, ownership authority, or lifetime validity.

## Consequences

Trusted assumptions are visible in source and semantically distinct from automatically established guarantees. Once project-authorized they may be used identically to proved guarantees; a false assertion makes the program or supplied environment non-conforming, without a required runtime fallback. Mechanically checked proof blocks are deferred under `OPEN-GUARANTEE-001`.

## Evidence

- [syntax v2: Guarantees and Laws](../../archive/syntax_v2.md#guarantees-and-laws)
- [architecture v5: General semantic guarantees and laws](../../archive/foundational_architecture_v5.md#general-semantic-guarantees-and-laws)
- [Owning specification rule](../../specification/09-generics-operations-and-units.md#migrated-src-syn-guarantee-001)
