# DEC-BRIDGE-008 — Nested bridge method declarations and contextual pairing

- **Status:** Accepted declaration layout; parameter/result syntax and full grammar remain open
- **Date:** 2026-10-08

## Context

[PROP-BRIDGE-002](../proposals/bridge-callable-declarations.md) compared method contracts inside their bridge types with separate externally associated declarations. The user selected the nested layout, removing repeated qualification of a member whose enclosing representation bridge type already identifies the semantic type.

## Decision

Semantic bridge functions use `bridge KIND name(...) -> ...`; their representation implementations use `implements bridge KIND api::name(...) -> ...` with an explicitly named semantic contract. Semantic bridge methods are declared as signature-only members inside `bridge struct`. Their representation bridge declarations appear inside the corresponding `implements bridge struct`.

An enclosing `implements bridge struct api::File` establishes the semantic owner for nested bridge methods. A member uses the local name, such as `implements bridge MAPPING isOpen(...)`, rather than repeating `api::File.isOpen`. The `implements bridge` marker and explicitly paired enclosing type establish the member implementation context; this does not authorize implicit pairing of unrelated ordinary functions or structs.

[DEC-BRIDGE-010](bridged-object-identity-and-receivers.md) clarifies that this is one File identity with one selected implementation. A method's `this` already refers to that File and needs no conversion to access its representation-defined fields or methods under ordinary access rules.

The selected shape is:

```text
-- api.skiss
bridge MAPPING negate(value: bool) -> bool

bridge struct File {
    bridge MAPPING isOpen(this: File) -> bool
}

-- backend.rskiss
implements bridge MAPPING api::negate(value: bool) -> bool {
    ... -- ordinary function implementation
}

implements bridge struct api::File {
    ... -- hidden fields and lifecycle methods

    implements bridge MAPPING isOpen(this: File) -> bool {
        ... -- ordinary method implementation
    }
}
```

This is an accepted declaration layout, not a complete executable grammar. Lifecycle conformance and implementation bodies are omitted. The user explicitly left parameter and result handling uncertain because the dialects have different types. The shared `bool` example does not require equal signatures, make semantic-only types usable as ordinary representation values, or establish any implicit mapping.

Semantic method declarations expose representation-implemented methods; they introduce no semantic fields or method bodies. Methods retain method calls and functions retain function calls under [DEC-CALLABLE-001](method-and-function-call-forms.md).

## Relationship to earlier decisions

This resolves method-declaration placement left open by [DEC-BRIDGE-006](opaque-bridged-types-and-cleanup.md) and refines [DEC-BRIDGE-003](declarative-bridge-mapping.md)'s preliminary vocabulary. It preserves explicit type pairing under [DEC-BRIDGE-001](bridge-declaration-pairing.md), whole-boundary N:M correspondence under [DEC-BRIDGE-002](whole-boundary-bridge-mapping.md), and statically total logical mappings under [DEC-BRIDGE-004](proof-only-bridge-mapping.md).

Remaining declaration/reference productions, conversion families, visibility, generic/signature matching, and boundary contracts remain open. DEC-BRIDGE-011 confirms ordinary function and method bodies; mapping-clause and special body-grammar questions are superseded. Proposed alternatives concerning symbolic semantic signatures are not decisions and must explicitly identify any changes to earlier dialect restrictions.

[DEC-BRIDGE-009](bridge-local-semantic-parameters.md) subsequently selects explicit semantic-facing parameters on representation bridge declarations, with privilege confined to each `implements bridge` callable and component conversions written directly or through named bindings. Result details, lookup, receiver/backing conversions, and complete productions remain open.

The later P5-RESULT-01 answer under DEC-BRIDGE-009 selects mirrored semantic result contracts and bridge-local construction, including for nested bridge methods. Exact type-name lookup, receiver/backing conversions, and complete productions remain open.

## Evidence

- User supplied the selected declaration sketch on 2026-10-08 and said: “I like this the best, I don't think we should repeat `api::File.isOpen()` when we've already defined `api::File`.”
- User explicitly requested further consideration of parameter and result options, prioritizing prevention of representation values leaking into semantic source while also noting difficulties in the reverse direction.
