# DEC-NUMERIC-001 — Bounds-Only Infinity

- **Status:** Accepted
- **Date:** 2026-09-06

## Context

Syntax v2 uses `inf` in open-ended domains while saying it is not a value. Foundational architecture v5 describes positive and negative infinity as valid semantic-real values. The two claims produce different value sets and exceptional arithmetic behavior.

## Decision

`inf`, `+inf`, and `-inf` are domain-bound sentinels only. They are never values of semantic `real<P>` or any other semantic numeric type.

## Consequences

Open-ended domains retain concise syntax without adding infinity to semantic value sets. Finite range and exceptional results such as overflow or division by zero remain unresolved under `OPEN-NUMERIC-001`.

## Evidence

- [syntax v2: Domains](../../archive/syntax_v2.md#domains)
- [architecture v5: Reals](../../archive/foundational_architecture_v5.md#reals)
- [Owning specification rule](../../specification/05-types-and-static-semantics.md#migrated-src-syn-domains-001)
