# DEC-BRIDGE-010 — One bridged type/function identity and ordinary receiver access

- **Status:** Accepted clarification
- **Date:** 2026-10-11

## Context

The assistant incorrectly treated semantic `bridge struct File` and representation `implements bridge struct api::File` as two independent File types requiring conversion of a method receiver. That led to an unnecessary receiver-choice question and an incorrect application of the accepted general conversion-and-call form. The user clarified that a method in File already has a File receiver, and that a bridged object/function has one implementation.

The user then made the identity principle explicit: bridge connects declarations and implementations across the dialect border. A function with an implementation is one function; a type with an implementation is one type. Crossing the dialect border does not create a second entity.

## Clarification

The semantic bridge declaration and its explicitly linked representation struct implementation describe one bridged type and object identity. The representation declaration implements that semantic contract; it does not introduce a second counterpart File type that the current receiver must become.

The same rule applies to bridge callables. The authoritative declaration and its `implements bridge` body are declaration and implementation of one function or method, not two independent callables needing to be converted into each other. A separately declared helper remains a separate ordinary helper if the implementation chooses to call it; such a helper is not required merely because the function crosses dialects.

Bridge's role here is to connect that one entity across the dialect border. Explicit declaration/implementation linkage, source privileges, component mappings, and previously accepted ownership/lifecycle checks enforce the crossing; they do not add a separate wrapper identity. This clarification does not repeal those earlier contracts.

Within a method declared in that representation struct implementation, `this` already denotes the File object being implemented. The method may use its representation-defined fields and methods through ordinary receiver access, subject to existing visibility, const/mut authority, ownership, lifetime, and effect rules. A regular method call has the ordinary form:

```text
return this.isOpenNative()
```

No `this to File`, duplicate receiver object, special backing-view conversion, or automatic receiver-conversion mechanism is required. This is normal access in the struct's implementation context, not an implicit conversion or weakening of semantic-only argument restrictions.

Every bridged type or callable declared in the selected package's module closure requires exactly one matching implementation for the compilation target, even when unused. The subsequent package-based selection decision in DEC-BRIDGE-001 uses existing package roots and transitive module dependencies; no separate discovery or target-selection syntax is introduced.

The distinct semantic and representation numeric/storage type families retain their established rules. Actual cross-type mappings, such as semantic real components to `f32`, still use explicit bridge-local conversions. An ordinary semantic Vector3 still needs no representation Vector3 counterpart. No implicit conversion of unrelated semantic-only values into helper calls is introduced.

## Corrections and remaining work

This corrects the assistant's interpretation of DEC-BRIDGE-006/008 and the receiver paragraphs added to DEC-BRIDGE-009. The P5-RECEIVER-01 question and File self-conversion examples are withdrawn. Earlier general discussion of converting to a genuinely different admitted type does not apply to converting this receiver to its own File type.

Ordinary module qualification and lookup remain governed by SPEC-04; this clarification does not introduce separate semantic/native File namespaces or signature-dependent lookup. Subsequent decisions reuse ordinary generic and ownership rules and resolve lifecycle signatures and package-based implementation selection. Complete bridge productions and boundary-validation integration remain specification work.

## Evidence

- User clarification on 2026-10-11: a receiver in a File method is already File, so conversion to File is unnecessary.
- User stated that bridged objects/functions have one implementation.
- User explicitly clarified on 2026-10-11 that a function with an implementation is one function and a type with an implementation is one type, whose bridge role is crossing the dialect border.
- [DEC-BRIDGE-006 opaque bridged type declarations](opaque-bridged-types-and-cleanup.md)
- [DEC-BRIDGE-008 nested method declarations](nested-bridge-callable-declarations.md)
- [DEC-BRIDGE-001 selected callable implementation](bridge-declaration-pairing.md)
- [SPEC-04 scope lookup](../../specification/04-names-modules-and-programs.md#scope-lookup-and-overloads)
