# DEC-BRIDGE-012 — Dialect-difference conversions and ordinary shared types

- **Status:** Accepted coverage and boundary-only specialization policy
- **Date:** 2026-10-11

## Context

After DEC-BRIDGE-011 established ordinary bridge function bodies, the assistant listed conversion inventory and specification assembly as remaining work. The user clarified that all differing semantic/representation type families must be translatable, shared types need no explicit translation, aggregates should use ordinary language mechanisms, and bridge functions are special only where needed to cross the dialect border.

## Decision

### Conversion coverage

The cross-dialect `to` families must cover all documented type differences between the semantic and representation dialects in both directions. Coverage is not a separately selected subset of the first-compiler baseline. This includes semantic numeric values and their representation-specific numeric forms, and semantic text and its explicit representation encodings/storage contracts.

Each concrete conversion still follows its source and target value meanings and the existing range, precision, encoding, validity, domain, and ownership requirements. Complete family coverage does not make an unsuitable representation valid for every possible source value. Logical cross-dialect conversions remain statically total from established source facts; ordinary explicit validation/refinement may establish those facts before conversion. Operational failure remains limited to declared ordinary errors. Accepted rounding, guarantee establishment, and trusted-axiom rules are unchanged.

Same-dialect numeric and unit conversions retain their ordinary rules. Sealed C carriers and foreign ABI conversions remain governed by their separate lexical foreign environment; this decision does not merge that boundary with the semantic/representation bridge.

### Shared types and aggregates

A type available with the same identity and meaning in both dialects uses ordinary type compatibility across the bridge. The dialect crossing alone requires no explicit `to`. Shared `bool`, error identities/domains, and `none` retain their existing meanings. The same rule applies to any other type genuinely available unchanged in both dialects, subject to ordinary guarantees, access, ownership, and lifetime checks.

Aggregate declarations, construction, member access, iteration, and mutation are ordinary language features. Transform an aggregate with ordinary code and explicitly convert only constituents whose types differ across dialects. There is no special aggregate-mapping language, implicit recursive aggregate converter, or general nominal `to` dispatch. Separately declared nominal types do not become identical through matching fields or spelling.

An opaque bridged type already has one identity under DEC-BRIDGE-010. Its ordinary representation-side construction and ownership transfer do not require conversion to a second counterpart of itself.

### Ordinary callable rules; special permissions only for crossing

DEC-BRIDGE-011 applies to the whole function implementation model. Bridge functions reuse ordinary declaration, qualification, visibility, scope, overload/generic, typing, callable-kind, execution, error, ownership, and cleanup rules. Specification assembly must reuse those rules rather than inventing an independent bridge language or generic-matching system. The existing explicit semantic contract and `implements bridge` linkage still identify the one callable being implemented.

Bridge-only functionality is justified only by crossing needs: semantic-facing signatures and typed local values inside representation implementations, explicit cross-dialect conversion, construction/publication of semantic results, and enforcement of the boundary's guarantees and authority. It does not create alternative rules for ordinary programming constructs or make semantic-only values generally available outside the bridge.

The previously selected semantic-value forwarding/escape restrictions, no implicit cross-type conversion, complete publication guarantees, and opaque-type lifecycle contracts remain in force. Callable kind is still the function's declared ordinary kind; the fixed universal BEYOND lifecycle-hook contract applies only when those hooks are invoked.

## Finalization work

Conversion coverage, shared-type pass-through, ordinary aggregate handling, and ordinary callable semantics are settled decisions. Remaining work is to write and check the concrete conversion cases, reuse ordinary productions/rules in bridge declaration grammar, and verify representative boundary examples. Any remaining question must concern a concrete crossing fact not already supplied by ordinary language rules or accepted decisions. This record does not claim that the full conversion specification or Phase 5 is complete.

## Evidence

- User on 2026-10-11: "The available `to` representations should be between the differing types between the semantic and representation dialect. We need to be able to translate between all of them."
- User: "We shouldn't try to be fancy with aggregate types and anything allowed that's the same in both dialects doesn't need explicit translation."
- User reaffirmed that bridge functions are ordinary functions except for crossing the border.
- User clarified: "there is special functionality only allowed in the bridge, but that should only be for bridging related needs."
- [DEC-BRIDGE-011 ordinary bridge function implementations](ordinary-bridge-function-bodies.md)
- [DEC-BRIDGE-010 one bridged identity](bridged-object-identity-and-receivers.md)
- [DEC-BRIDGE-009 signatures, type privileges, and rounding](bridge-local-semantic-parameters.md)
- [DEC-BRIDGE-004 total logical conversions](proof-only-bridge-mapping.md)
