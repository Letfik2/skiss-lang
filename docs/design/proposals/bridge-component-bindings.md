# PROP-BRIDGE-003 — Component mappings using existing syntax

- **Status:** Forms 2 and 3, explicit signatures, and result construction selected under DEC-BRIDGE-009; ordinary bodies confirmed by DEC-BRIDGE-011; declaration grammar and conversions remain open
- **Normative:** No
- **Date:** 2026-10-08
- **Last updated:** 2026-10-11
- **Related items:** `OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, `OPEN-PARSER-001`, `P5-MAPPING-01`

## Purpose and source basis

Current body model: [DEC-BRIDGE-011](../decisions/ordinary-bridge-function-bodies.md) confirms ordinary function implementations. Earlier declarative restrictions and symbolic-endpoint-only descriptions in the unselected alternatives are historical. Selected forms 2 and 3 use ordinary statements and expressions with bridge-local type privileges and explicit conversion checks.

The user requested ways to express direct semantic aggregate-to-components mappings with existing syntax, or the smallest justified additions. These alternatives refine the signature discussion in [PROP-BRIDGE-002](bridge-callable-declarations.md) without introducing its earlier `map`/`call`/`using` vocabulary.

Existing syntax supplies typed bindings, field selection, `to`, ordinary invocation, `return`, struct construction, and direct multi-result invocation binding. [DEC-BRIDGE-002](../decisions/whole-boundary-bridge-mapping.md) permits N:M correspondence without counterpart aggregate declarations. DEC-BRIDGE-011 supersedes [DEC-BRIDGE-003](../decisions/declarative-bridge-mapping.md)'s declarative body restriction; [DEC-BRIDGE-004](../decisions/proof-only-bridge-mapping.md) still requires total logical conversions. [DEC-BRIDGE-008](../decisions/nested-bridge-callable-declarations.md) supplies the selected nested declaration layout.

DEC-BRIDGE-012 requires coverage of all documented dialect-specific type differences and ordinary callable-rule reuse. Concrete conversion-case specifications and integration of the selected declaration prefixes with ordinary grammar still need completion. Body bindings and invocations use ordinary grammar and execution rules; they do not require a separate endpoint-binding language. The existing `to` operator alone does not authorize an unspecified conversion. Bridge-local semantic values do not become generally available outside that context.

On 2026-10-11 the user selected forms 2 and 3 together, requiring an explicit semantic-facing parameter list on `implements bridge` and allowing semantic parameters only as a bridge-local privilege. [DEC-BRIDGE-009](../decisions/bridge-local-semantic-parameters.md) is the accepted record. The updated examples below include that parameter list; earlier header-omission discussion is superseded. Semantic-only values may not escape into ordinary representation code or be forwarded directly into other calls.

## Shared example

Assume semantic `Vector3` has accessible real-valued `x`, `y`, and `z` fields whose domains and precision permit the selected `f32` mapping. The compiler would reject an unproved or incompatible scalar mapping. No unrestricted-real-to-`f32` promise is made.

P5-NUMERIC-01 now fixes rounding for admitted bridge `to f16`, `to f32`, and `to f64` conversions to nearest with ties away from zero, as recorded in DEC-BRIDGE-009. This does not replace the required domain/precision proof or settle unrelated native arithmetic and foreign conversion behavior.

```text
-- api.skiss
bridge MAPPING isZero(v: Vector3) -> bool

-- backend.rskiss
MAPPING isZeroNative(x: f32, y: f32, z: f32) -> bool {
    return x == 0 and y == 0 and z == 0
}
```

The predicate illustrates wiring only; it is not a guarantee that a particular rounded numeric mapping preserves exact-zero tests. A concrete implementation must preserve any semantic guarantees of its public operation. The shared `bool` result avoids concealing the input issue behind further result conversion; aggregate results are considered separately below.

`v` is the explicitly declared semantic-facing parameter, available within its ordinary function body through the bridge-local privilege. `v.x` is its permitted field projection. Native `x`, `y`, and `z` are ordinary representation values. Explicit conversions determine correspondence; matching native parameter names do not imply it.

## Option 1 — Mappings on native parameter declarations

```text
implements bridge MAPPING api::isZero(
    x: f32 = v.x to f32,
    y: f32 = v.y to f32,
    z: f32 = v.z to f32
) -> bool {
    return isZeroNative(x, y, z)
}
```

The selected native signature remains visible on the bridge implementation. Each parameter explicitly identifies its semantic source and scalar conversion. The body selects the ordinary representation callable and connects its returned shared value to the semantic result endpoint.

New grammar: initializer-like expressions on bridge implementation parameters. Here `=` means endpoint-to-native argument materialization; it is not a default argument and cannot introduce default-argument behavior into ordinary functions. The expressions form declarative mappings scheduled and checked by the compiler. General semantic computation is unavailable. The body remains restricted declarative wiring rather than an arbitrary imperative bridge body.

Benefits: native types and correspondence appear together; close to the user's selected signature shape. Costs: a special meaning for parameter initializers and a still-open output-binding grammar when semantic and native results differ.

## Option 2 — Map directly at an ordinary-looking invocation

```text
implements bridge MAPPING api::isZero(v: api::Vector3) -> bool {
    return isZeroNative(
        v.x to f32,
        v.y to f32,
        v.z to f32
    )
}
```

The bridge references the semantic contract; the explicitly selected native callable supplies its native signature. Argument expressions state exactly which semantic field supplies each native argument and how it is materialized. `return` explicitly associates the native call's shared `bool` result with the semantic result.

Updated requirement: the implementation explicitly writes its semantic-facing parameters. Under DEC-BRIDGE-011 this is an ordinary function body: parameters and projections retain their bridge-local type privilege, conversions are compiler-understood, and calls are ordinary invocations. Normal control flow and expression rules apply. Direct forwarding or escape of semantic-only values remains subject to the previously accepted dialect restrictions.

Benefits: least repeated signature text; no new clause words or parameter-initializer form. Cost: native signature is found at the explicitly named helper, and complex correspondence may become hard to read inline.

## Option 3 — Named bindings before the invocation

```text
implements bridge MAPPING api::isZero(v: api::Vector3) -> bool {
    x: f32 = v.x to f32
    y: f32 = v.y to f32
    z: f32 = v.z to f32

    return isZeroNative(x, y, z)
}
```

This is option 2 with existing typed binding syntax for explicit intermediate mappings. It need not be a separate mapping system or mutually exclusive alternative.

Under DEC-BRIDGE-011 these are ordinary typed local bindings in an ordinary imperative scope. Normal branches, loops, mutation, expressions, evaluation order, failure, and cleanup apply wherever the callable/type/access contracts permit them. There is no special dependency scheduler or body whitelist. DEC-BRIDGE-004's totality requirement and explicit conversion/guarantee checks remain in force.

Benefits: target types and source fields stay explicit; intermediate components can be named and reused. Cost: the intermediate bindings add source text. Their scope and execution order are ordinary language rules.

User selected options 2 and 3 as direct and named-binding versions of the same mapping syntax, with explicit semantic-facing parameters and bridge-local privilege under DEC-BRIDGE-009. Option 1 remains an unselected discussion alternative.

## Aggregate results using construction syntax

For a semantic bridge returning `Vector3`, a native helper could return three ordinary temporary result components. Existing direct multi-result binding can receive them:

```text
rx: f32, ry: f32, rz: f32 = nativeComponents(...)
```

The user confirmed bridge-local construction of the declared semantic result on 2026-10-11. The accepted shape reuses explicit construction and conversion syntax:

```text
return api::Vector3 {
    x = rx to real<4>,
    y = ry to real<4>,
    z = rz to real<4>
}
```

This example assumes those are the declared semantic field types and the native success contracts already establish their required range, precision, and other guarantees. The semantic result type is repeated explicitly on `implements bridge`; its construction is privileged only within that bridge and its declared result publication. It does not make semantic `Vector3` usable in ordinary representation/helper calls or outside the bridge. The scalar conversions are bridge-context relationships. Exact target/type-name resolution and conversion verification still require specification.

There is no general tuple expression: the three native components arrive through a direct multi-result invocation, as required by SPEC-03. More complex ownership, sum-result, allocation, and cleanup mappings would require their own explicit rules; these numeric sketches do not silently settle them.

## Remaining choices and checks

Receiver correction on 2026-10-11: the earlier File receiver-conversion example was based on an incorrect interpretation and is withdrawn. DEC-BRIDGE-010 clarifies that a method in the representation File implementation already has that File receiver and uses ordinary receiver access. There is no second counterpart File type to convert into. Explicit conversions remain relevant for actual cross-type mappings, such as Vector3 components to `f32`.

Forms 2 and 3, explicit semantic-facing parameter/result contracts, and bridge-local result construction are selected. DEC-BRIDGE-011 confirms ordinary implementation bodies and execution rules. DEC-BRIDGE-012 settles full conversion coverage, shared-type pass-through, and ordinary aggregate/callable handling. Remaining written declaration productions, concrete conversion cases, and boundary-specific ownership, publication, and guarantee checks need completion; ordinary body construct permissions and scheduling are settled.
