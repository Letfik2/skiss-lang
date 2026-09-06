# DEC-SUM-001 — Repeated Sum Alternatives

- **Status:** Accepted
- **Date:** 2026-09-06

## Context

Syntax v2 rejects repeated named alternatives, while foundational architecture v5 states that `T | T` normalizes to `T`. Those rules disagree semantically about whether repetition is invalid or redundant.

## Decision

Every repeated alternative in a sum type is invalid, including anonymous repetition such as `T | T`. A diagnostic must identify the repeated alternative. No sum form silently normalizes duplicates away.

## Consequences

The rule is uniform for named and anonymous sums. It supersedes the duplicate-normalization statement in foundational architecture v5 and preserves syntax v2's rejection model. This decision does not define general type equivalence; that remains open.

## Evidence

- [syntax v2: Sums](../../archive/syntax_v2.md#sums)
- [architecture v5: Sums](../../archive/foundational_architecture_v5.md#sums)
- [Owning specification rule](../../specification/05-types-and-static-semantics.md#migrated-src-syn-sum-001)

