# DEC-BRIDGE-004 — Proof-only logical bridge mapping

- **Status:** Accepted
- **Date:** 2026-09-18

## Context

A representation value may be ordinary Skiss rather than a sealed foreign carrier and still fail to establish a semantic contract. For example, `u32` alone does not establish `int d[0, 100]`. Performing that check implicitly at the bridge would make acceptance and failure depend on runtime input while obscuring the missing representation-side guarantee.

Some otherwise total semantic mappings also require runtime work. Every semantic `str` has a UTF-8 encoding, but materializing owned or temporary encoded storage may allocate and therefore fail operationally.

## Decision

Current reading: [DEC-PROTOCOL-003](registered-text-encoding-conversions.md) subsequently extends this policy specifically for explicitly written registered text `to` conversions. They perform checked codec validation and may produce ordinary declared conversion errors, handled or propagated normally. This does not permit implicit bridge validity checks or undeclared failures; numeric and other logical conversion families retain the proof-only policy below.

Every logical value and guarantee mapping at the semantic/representation bridge must be statically proven total from the declared source endpoint type and its established guarantees to the declared destination endpoint. If the compiler cannot prove that total mapping, the bridge implementation is invalid. The bridge performs no implicit value-dependent validation and introduces no implicit `BadConversion` alternative.

Data-dependent validation occurs before the bridge crossing in the dialect that can inspect the value. A representation callable must return a success value whose type carries every guarantee needed for the semantic mapping, or return an explicit ordinary error alternative. The same rule applies downward: semantic input guarantees must prove that the required representation is valid, or semantic code must validate or narrow the value before invoking the bridge.

DEC-BRIDGE-011 clarifies that the representation-side bridge implementation is itself an ordinary callable body. Explicit validation and flow refinement may occur there before an actual conversion or semantic publication; no separate helper is required merely to hold that control flow. The compiler still proves each executed logical conversion total from the facts established at that point. This adds no implicit boundary test or undeclared failure.

The bridge may rely on guarantees already established under the language's normal guarantee rules, including tracked provenance from a project-authorized `by axiom`; it does not silently establish or trust a missing guarantee itself.

Operational materialization may fail even when its logical mapping is total. Allocation, resource acquisition, encoding storage, copying, and similar runtime work may produce only error alternatives explicitly declared by the semantic bridge contract. These remain ordinary sum-result errors. The compiler never adds an undeclared failure alternative.

Foreign `to` conversions and their possible `BadConversion` remain confined to the lexical `foreign C` adapter under `DEC-ABI-001`. A representation adapter must handle or expose such failure through its ordinary representation-facing result before the semantic bridge mapping is checked.

## Consequences

Bridge success never depends on an implicit runtime validity test. Representation implementations expose refined success types and explicit failures, making their proof obligations inspectable and independently testable.

A bridge invocation still may fail for declared operational reasons. It returns one complete declared result alternative; partial semantic results do not escape. Temporaries and partially materialized values follow ordinary deterministic cleanup. External effects already performed by a representation callable are not rolled back by a later declared materialization failure.

## Evidence

- User decision recorded during Phase 5 specification iteration on 2026-09-18.
- [`DEC-GUARANTEE-001` trusted axioms](trusted-axioms.md)
- [`DEC-ABI-001` C ABI foreign-binding and sealed-carrier model](c-abi-foreign-bindings.md)
- [`DEC-BRIDGE-003` declarative bridge endpoint mapping](declarative-bridge-mapping.md)
