# PROP-BRIDGE-002 — Bridge function and method declaration layouts

- **Status:** Nested layout selected under DEC-BRIDGE-008; explicit signatures, component bindings, and result construction selected under DEC-BRIDGE-009; ordinary bodies confirmed by DEC-BRIDGE-011; declaration grammar and conversions remain open
- **Normative:** No
- **Date:** 2026-10-08
- **Last updated:** 2026-10-11
- **Related items:** `OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, `OPEN-PARSER-001`, `P5-API-02`

## Source basis and limits

Current body model: [DEC-BRIDGE-011](../decisions/ordinary-bridge-function-bodies.md) confirms ordinary function implementations. Older declarative-body and symbolic-endpoint explanations in historical signature alternatives are superseded. Selected bridge bodies use ordinary grammar and execution; separate helpers are optional.

[DEC-BRIDGE-001](../decisions/bridge-declaration-pairing.md) requires an authoritative semantic declaration and an explicitly linked representation implementation. [DEC-BRIDGE-003](../decisions/declarative-bridge-mapping.md) supplies the retained declaration vocabulary; DEC-BRIDGE-011 supersedes its historical declarative body model. [DEC-BRIDGE-006](../decisions/opaque-bridged-types-and-cleanup.md) keeps semantic bridged types opaque while leaving exposure of representation-defined methods open. [DEC-CALLABLE-001](../decisions/method-and-function-call-forms.md) requires methods and functions to retain their distinct invocation forms.

The user selected the nested Option A layout with a refinement: nested representation methods use local names because the enclosing `implements bridge struct api::File` already establishes the semantic owner. This is recorded in [DEC-BRIDGE-008](../decisions/nested-bridge-callable-declarations.md). Option B is retained as an unselected discussion alternative. Parameter/result handling remains open. Signature-only semantic members describe representation-implemented operations, not additional semantic method bodies.

All code is illustrative, incomplete proposed syntax. Keyword placement, qualified declaration names, member identity, and implementation-local naming are not settled grammar. For readability, `api` denotes the semantic module and `File` in representation signatures denotes its local representation implementation, not an ordinary semantic-dialect value. `...` denotes omitted design, not executable syntax. Hidden fields, required lifecycle conformance, and lifecycle bodies are omitted. No mapping clause vocabulary is proposed here; mappings remain explicit even when types happen to have identical spelling.

## Shared function sketch

Both options use the same modifier pattern for a function:

```text
-- api.skiss
bridge MAPPING negate(value: bool) -> bool

-- backend.rskiss
implements bridge MAPPING api::negate(value: bool) -> bool {
    ... -- ordinary function implementation
}
```

The semantic declaration supplies the public contract. The representation declaration explicitly identifies that contract and supplies its ordinary function implementation. Explicit conversions express any required boundary correspondence; no extra mapping body or separate native helper is required.

## Option A — Method contracts inside their types

```text
-- api.skiss
bridge struct File {
    bridge MAPPING isOpen(this: File) -> bool
}

-- backend.rskiss
implements bridge struct api::File {
    ... -- hidden fields and lifecycle contract

    implements bridge MAPPING isOpen(this: File) -> bool {
        ... -- ordinary method implementation
    }
}
```

The same `bridge` / `implements bridge` pattern marks functions and methods. A method's placement within its type establishes that it is a member. The explicitly paired representation type supplies the semantic owner, so its nested bridge method uses the local member name. The semantic type has no fields or method bodies.

This follows the existing pattern of declaring methods within structs and keeps a type's public method contracts together. It requires grammar for signature-only bridge members. The proposed qualified member reference is not a decision about exact pairing syntax.

## Option B — Method contracts declared separately with an explicit owner

```text
-- api.skiss
bridge struct File

bridge MAPPING File.isOpen(this: File) -> bool

-- backend.rskiss
implements bridge struct api::File {
    ... -- hidden fields and lifecycle contract
}

implements bridge MAPPING api::File.isOpen(this: File) -> bool {
    ... -- ordinary method implementation
}
```

Functions and methods use parallel top-level paired declarations. The explicit owning type in `File.isOpen` makes this a method declaration, not a function with member-call sugar.

This keeps the semantic opaque-type declaration minimal and makes the paired callable declarations visually uniform. It introduces an externally declared method form, requiring rules for association with the owning type, placement, visibility, and duplicate declarations. The sketch does not grant unrelated modules extension-method authority; that remains a separate question if this option is selected.

## Invocation and comparison

Both sketches preserve:

```text
inverted: bool = negate(true)  -- function
open: bool = file.isOpen()    -- method; file already established
```

The method is not invoked as `isOpen(file)`, and the function is not invoked as `true.negate()`.

| Aspect | Option A | Option B |
| --- | --- | --- |
| Function declaration pattern | Paired top-level declarations | Same |
| Method contract location | Inside semantic bridge type | Separate declaration naming owning type |
| Representation member implementation | Inside representation bridge type | Separate declaration naming semantic member |
| New grammar requirement | Signature-only bridge members | External method declarations and owner association |
| Semantic backing | Opaque | Opaque |
| Mapping rules | Explicit conversions in ordinary function bodies | Same |

Option A's nested layout is now selected with local member names. This does not settle parameter/result handling, mapping clauses, target selection, or lifecycle signatures.

## Parameter and result alternatives

Historical discussion below predates [DEC-BRIDGE-009](../decisions/bridge-local-semantic-parameters.md). On 2026-10-11 the user selected direct conversion and named binding forms from PROP-BRIDGE-003, with mandatory explicit semantic-facing parameters on `implements bridge` and semantic access privileged only within that callable. Earlier suggestions to omit parameters or prohibit all semantic parameter declarations on the representation side are superseded. None of the earlier signature alternatives is selected unchanged; mirrored semantic result contracts and bridge-local construction are also selected. Exact type-name lookup, conversion rules, and full grammar remain open.

The earlier shared-`bool` examples concealed the dialect mismatch. The following alternatives use semantic `str` and a user-defined representation type `TextStorage` to make it visible. `TextStorage` is a placeholder for representation-owned text storage with explicit encoding, framing, validity, and lifetime guarantees; it is not a new predefined type. An unvalidated byte array would not establish a total mapping to `str`. Any materialization failure must already be admitted by the semantic contract under DEC-BRIDGE-004.

The shared semantic function contract is:

```text
-- api.skiss
bridge BEYOND<filesystem> openFile(path: str)
    -> File | error<IoError, Allocation>
```

These are illustrative signature-placement choices, not final mapping syntax or implementation code. The same choice applies to nested bridge methods, whose names remain local under DEC-BRIDGE-008.

### Signature option 1 — Native representation signature on the implementation

```text
-- backend.rskiss
implements bridge BEYOND<filesystem> api::openFile(path: TextStorage)
    -> File | error<IoError, Allocation> {
    ... -- explicit symbolic semantic-endpoint/native-endpoint mappings
}
```

The `.skiss` signature uses semantic types and the `.rskiss` signature uses representation types. Semantic input/result endpoints are obtained from the explicitly referenced contract; `str` is never an ordinary representation runtime type. This directly preserves DEC-BRIDGE-001 and DEC-BRIDGE-003. Native arity and result structure may differ under DEC-BRIDGE-002; identical parameter names do not create correspondence. Cost: binding authors must describe two signatures and their explicit whole-boundary mapping.

### Signature option 2 — Reference the semantic contract; bind a separately typed native callable

```text
-- backend.rskiss
BEYOND<filesystem> openNative(path: TextStorage)
    -> File | error<IoError, Allocation> {
    ... -- ordinary representation implementation
}

implements bridge BEYOND<filesystem> api::openFile {
    ... -- explicitly bind openNative and map its typed endpoints
}
```

The bridge declaration obtains symbolic semantic endpoints from `api::openFile`. An explicitly selected ordinary representation callable supplies native parameter and result types, so its signature need not be repeated on the bridge declaration. No ordinary semantic values enter `.rskiss`. This preserves the accepted isolation and whole-boundary mapping model, but refines the selected declaration shape by omitting its native parameter/result list. It depends on the still-open representation-call binding clauses. It does not infer mappings from the native helper's signature.

### Signature option 3 — Repeat semantic signature as bridge-only symbolic declarations

```text
-- backend.rskiss
implements bridge BEYOND<filesystem> api::openFile(path: str)
    -> File | error<IoError, Allocation> {
    ... -- symbolic semantic endpoints mapped to a native callable
}
```

Here `path: str` declares a symbolic semantic endpoint, not a usable representation variable. Native code still consumes `TextStorage` through an explicitly bound representation callable. This would extend DEC-BRIDGE-001's representation-side signature restriction to permit semantic type references in this specific symbolic header context. It retains DEC-BRIDGE-003's prohibition on ordinary semantic values in representation expressions. The semantic module's contract remains authoritative, and repeated endpoint types must match it rather than redefine it. An explicit rule for distinguishing symbolic endpoint types from local representation types, particularly for paired `File`, would be required.

Cost: repeating the public signature and giving bridge headers a special type-resolution meaning. Benefit: the public contract is visible at the implementation declaration. It does not by itself solve native signature or N:M mapping syntax.

### Boundary shared by the options

Representation-only types do not appear in semantic source. Referring to a semantic contract or describing a symbolic endpoint is distinct from making semantic `str`, `int`, or `real<P>` ordinary runtime values in representation code. Allowing the latter would require a broader revision of DEC-BRIDGE-001 and DEC-BRIDGE-003 and is not selected here.

Recommendation for discussion: option 1 keeps the user's selected declaration shape and follows the existing dialect separation directly. Option 2 is worth comparing if repeating the native signature is cumbersome. Option 3 requires a new symbolic-header exception. No signature option is selected.

## Explicit representation mapping refinement

The user asked how signature options 1 and 2 ensure correspondence with semantic types, whether every bridged semantic value needs a representation mapping, and requested more explicit mapping to representation types. This is a recorded preference for explicit mapping, not acceptance of the syntax below.

Subsequent clarification: the user was concerned about requiring a separately declared representation counterpart for every semantic aggregate. Their example is semantic `Vector3` mapping directly to three `f32` parameters. No counterpart representation `Vector3` is required. This already follows DEC-BRIDGE-002's N:M rule. Domain-totality checking is a separate obligation and does not require a catalogue of counterpart types. The user also emphasized restraint in adding syntax and questioned whether ABI-style machinery is necessary.

A representation signature alone does not establish semantic correspondence. DEC-BRIDGE-003 already requires explicit endpoint mapping, and DEC-BRIDGE-004 requires a statically total logical relationship. The previous signature sketches omitted the essential relationship. Neither a representation type's name nor matching parameter names establish it.

The mapping requirement applies to every value permitted by each crossing endpoint contract, not every semantic type everywhere in the language. A used boundary must cover all permitted inputs and every representation result alternative that can cross upward. Unsupported or unprovable mappings are compile errors. Whole-boundary N:M mappings remain available; there need not be one universal representation or a one-to-one mapper for each semantic type.

The following earlier clause layout is retained as an unselected discussion sketch. The user subsequently objected to introducing many new syntactic forms carelessly; it is not the preferred next-step proposal:

```text
-- api.skiss
bridge BEYOND<filesystem> openFile(path: str)
    -> File | error<IoError, Allocation>

-- backend.rskiss
implements bridge BEYOND<filesystem> api::openFile {
    map input.path -> nativePath: Utf8Text using Utf8
    call openNative(nativePath) -> nativeResult: FileResult
    map nativeResult -> result using FileHandoff
}
```

All mapping clauses, arrow uses, endpoint qualifiers, and recipe names in this sketch are proposed notation, not selected syntax. `input.path` and `result` are symbolic semantic endpoints inferred from the explicitly referenced semantic contract. `nativePath`, `nativeResult`, `Utf8Text`, and `FileResult` are ordinary representation bindings/types. `Utf8Text` and `FileResult` are placeholders for representation contracts, not predefined entities. `call` denotes a declarative binding to an ordinary representation callable, not an imperative escape into semantic computation.

`Utf8` would denote a compiler-understood or verifiable encoding relationship, not an arbitrary representation function invoked on a semantic `str`. The encoding relation and supported proof facts must be defined before this sketch becomes implementable. The name `Utf8Text` alone proves nothing. `FileHandoff` would cover the whole declared result sum: an established representation-backed `File` maps through its explicit type pairing with complete ownership/lifecycle transfer, and each ordinary error maps explicitly to its semantic alternative. These names do not introduce implicit error conversion or relax handoff requirements.

For each clause and the connected boundary, the specification must define checks for:

1. The semantic endpoint identity/type and the explicitly named native target type.
2. The exact correspondence, such as preserving Unicode text through a specified encoding, or preserving a mathematical integer value.
3. Total representability over the declared source domain, with all required guarantees established before crossing.
4. Ownership, access, lifetime, cleanup, dependency ordering, and complete result/error/resource coverage.
5. Materialization failure limited to the ordinary errors already declared by the semantic contract.

Known mapping primitives, mechanically supported compositions, and established guarantees could provide the proof basis. Exact primitive inventory and mapping proof rules are still open; the current decisions specify the obligation, not a complete algorithm. A project-authorized axiom may contribute only the facts allowed by DEC-GUARANTEE-001, and cannot establish type identity, initialization, ownership, or lifetime validity.

For example, `int d[0, 65535]` can preserve its integer value in `u16`; unrestricted `int` cannot use that mapping because many permitted values are unrepresentable. Likewise, a mapping requiring NUL-free text cannot accept unrestricted `str` without a source-domain restriction or prior semantic validation. Encoding materialization may still allocate and fail according to the declared operational contract. Upward conversion of arbitrary bytes to `str` requires prior representation-side validation; the bridge accepts only an already valid success representation or explicit declared error.

Reusable mapping recipes could reduce repetition, but do not replace callable-specific whole-boundary correspondence, ownership, failures, and effects. Recipe declaration and reuse syntax are not selected. This refinement may be expressed through explicit header annotations in signature option 1 or explicit clauses in signature option 2; the user has not selected either placement.

## Direct aggregate-to-components mapping and syntax restraint

The concrete correspondence requested by the user is:

```text
semantic parameter v: Vector3
    v.x corresponds to representation parameter x: f32
    v.y corresponds to representation parameter y: f32
    v.z corresponds to representation parameter z: f32
```

This is explanatory notation, not new source grammar. Under DEC-BRIDGE-011/012 the implementation uses ordinary typed parameters and field projections in its bridge-local scope. Explicit conversion supplies the native scalars to ordinary representation calls. No counterpart aggregate or symbolic-binding language is required. Field accessibility, required domain/precision guarantees, and ownership obligations still need checking. The compiler must reject a chosen `f32` mapping if it cannot satisfy the source's declared numeric contract.

The semantic bridge need not reproduce C ABI machinery. C ABI profiles and sealed C carriers describe an external machine interface whose rules come from headers and a target profile. A semantic/representation bridge connects the language's own contracts and ordinary representation types, with correspondence and lowering controlled by the compiler. A bridge implementation invoking C may separately use the existing foreign adapter, but that does not make every semantic bridge a foreign ABI adapter.

DEC-BRIDGE-012 settles full dialect-difference conversion coverage, ordinary shared/aggregate handling, and ordinary callable-rule reuse. Finalization writes the concrete conversion cases and integrates the selected prefixes with normal declaration grammar. Field selection, bindings, construction, calls, and execution keep their ordinary meanings. No standalone `map`/`call`/`using` language, mapping registry, or mandatory counterpart-type family is required.
