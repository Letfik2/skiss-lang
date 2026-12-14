# DEC-BRIDGE-009 — Explicit bridge-local semantic signatures, component bindings, and results

- **Status:** Accepted input/result contract direction and bridge-local construction; detailed grammar and conversion rules remain open
- **Date:** 2026-10-11

## Context

[PROP-BRIDGE-003](../proposals/bridge-component-bindings.md) compared parameter-attached mappings with direct invocation and named binding forms. The user selected forms 2 and 3 as variations of the same syntax, and required the representation `implements bridge` declaration to write its parameters explicitly. The user also selected a bridge-local privilege for semantic values, with errors for use outside that context or forwarding those values directly into other calls.

## Decision

An `implements bridge` callable explicitly declares the semantic-facing parameters and result contract it implements, including their types and applicable contract qualifiers. The declaration must agree with its explicitly linked semantic contract; parameters and result types cannot be omitted merely because the compiler could obtain them from the linked declaration. A no-result contract retains the ordinary no-result declaration form. Native helper parameters and results may have different types and arity and are stated by the explicitly selected ordinary representation callable.

Inside the `implements bridge` callable, semantic-typed parameters and their permitted field projections are available for bridge mapping. This is a privilege of that callable only. It does not make semantic-only types or values generally available to ordinary representation code, an enclosing representation struct, or a foreign adapter. Shared types retain their ordinary common-language rules.

The same bridge-local privilege applies to the declared semantic result type and construction of that result. Representation components may be explicitly converted to the declared semantic field types and assembled through existing struct construction syntax. Returning the established result across the declared bridge to semantic code is permitted; this does not allow that semantic-only value to be forwarded into another representation/helper call or stored in ordinary representation storage outside the privileged bridge context. Normal initialization, domain, precision, ownership, lifetime, failure, and cleanup requirements remain in force.

Both of the following forms are permitted:

- explicit conversion of a semantic field directly in an ordinary representation invocation;
- declaration-shaped typed bindings for converted representation components, followed by that call binding.

Semantic-only values and projections cannot be passed directly to other callables. A call receives the explicitly converted representation values. Using a semantic-only value outside the privileged bridge context, or forwarding it into a call without the required representation mapping, is a compile error. This includes extracting a semantic field and forwarding that field directly; putting a value in a local binding does not remove its dialect restriction.

Under [DEC-BRIDGE-011](ordinary-bridge-function-bodies.md), these are expressions and statements in an ordinary callable implementation body. There is no separate declarative body or statement whitelist. Ordinary control flow, mutation, loops, and error handling follow the callable's normal kind and type/access/ownership rules. The bridge-local semantic-value privilege and direct-forwarding/escape restrictions remain in force; ordinary body grammar adds no implicit mapping or general nominal `to` dispatch. Cross-dialect conversion families still need exact specification.

## Accepted forms

Assume the semantic contract is `bridge MAPPING isZero(v: Vector3) -> bool` and the component domains and precision permit the chosen `f32` mapping. Qualified `api::Vector3` below explicitly denotes the semantic contract type; ordinary SPEC-04 lookup, qualification, and collision rules apply. Complete bridge implementation-reference productions remain open.

```text
-- backend.rskiss: direct conversions
implements bridge MAPPING api::isZero(v: api::Vector3) -> bool {
    return isZeroNative(
        v.x to f32,
        v.y to f32,
        v.z to f32
    )
}
```

```text
-- backend.rskiss: named converted components
implements bridge MAPPING api::isZero(v: api::Vector3) -> bool {
    x: f32 = v.x to f32
    y: f32 = v.y to f32
    z: f32 = v.z to f32

    return isZeroNative(x, y, z)
}
```

`isZeroNative` is an ordinary representation function taking three `f32` parameters and returning shared `bool`. No representation `Vector3` declaration is required. A direct `isZeroNative(v.x, v.y, v.z)` using semantic-only field values is invalid, as is forwarding `v` into a separate callable. The conversion does not by itself prove that a particular rounded representation implementation preserves the operation's semantic behavior; normal guarantees and DEC-BRIDGE-004's totality obligations still apply.

This input rule also applies to nested bridge methods under DEC-BRIDGE-008. Their enclosing explicitly implemented type supplies the semantic owner and their representation declaration uses the local method name. Under [DEC-BRIDGE-010](bridged-object-identity-and-receivers.md), `this` in the representation File implementation already denotes that File object and uses ordinary representation-defined receiver access. No self-conversion or separate counterpart File type is required. The earlier receiver-conversion example was based on an incorrect interpretation and is withdrawn. Actual conversions between different semantic and representation types retain the explicit conversion-and-binding forms above.

The result rule likewise applies to bridge methods. For an ordinary semantic aggregate whose fields are declared as `real<4>`, the selected construction shape may be illustrated as follows, assuming the native success contract establishes every required field guarantee:

```text
implements bridge MAPPING api::makeVector() -> api::Vector3 {
    rx: f32, ry: f32, rz: f32 = nativeComponents()
    return api::Vector3 {
        x = rx to real<4>,
        y = ry to real<4>,
        z = rz to real<4>
    }
}
```

No representation `Vector3` is required. This construction permission applies to ordinary semantic result construction; it does not expose or permit semantic construction of an opaque bridged object's hidden backing, which retains DEC-BRIDGE-006's representation-side construction and complete handoff requirements. Exact target/type-name lookup and supported numeric conversions still require definition.

## Native floating-point conversion rounding

For an admitted bridge conversion from a semantic real to `f16`, `f32`, or `f64`, `to` uses round-to-nearest with ties away from zero. This fixes the native-target rounding result; it does not grant permission to map a source whose declared range or precision cannot be satisfied by that target. DEC-BRIDGE-004's statically total mapping requirement remains in force, and no implicit recoverable error is introduced.

Conversion/materialization into semantic `real<P>` retains SPEC-05's existing nearest, ties-away-from-zero rule. The native-target decision does not change ordinary representation arithmetic, foreign C conversion rules, or an unrelated floating-point environment. Their contracts must be defined by their owning rules.

## Supersession and preserved constraints

This creates a deliberate exception to DEC-BRIDGE-001's earlier restriction that a representation bridge declaration could use only shared and representation types. Its explicitly declared semantic parameters, result types, and result construction are now source-visible inside that bridge only. The semantic contract remains authoritative and does not name its backend.

It refines DEC-BRIDGE-003's endpoint model with explicit typed semantic parameter declarations and conversion, binding, invocation, and return forms. DEC-BRIDGE-011 subsequently confirms that these forms belong to an ordinary function implementation, superseding the restricted declarative body and special dependency-scheduling model. Compiler-owned boundary checks, ordinary evaluation/failure/cleanup rules, whole-boundary N:M correspondence under DEC-BRIDGE-002, and statically total logical conversions under DEC-BRIDGE-004 remain required.

The parameter/result-list omission in the original forms 2 and 3 is superseded. The user separately confirmed mirrored semantic results and bridge-local result construction in P5-RESULT-01 on 2026-10-11. Exact semantic type spelling and lookup rules remain open.

## Remaining specification work

- Integrate the selected declaration prefixes and explicitly repeated contracts with ordinary qualification, overload/generic rules, and callable contract checking under DEC-BRIDGE-012. No independent matching system is required; the File self-conversion question is resolved by DEC-BRIDGE-010.
- Write and verify the concrete conversion cases for all documented dialect-specific type differences. DEC-BRIDGE-012 settles full coverage, shared-type pass-through, and ordinary aggregate handling; existing range, precision, encoding, and guarantee requirements govern each case.
- Validate actual boundary type availability, publication, and ownership/lifetime examples against ordinary rules and the accepted crossing-only privileges. Ordinary function behaviour is settled under DEC-BRIDGE-011/012.

`OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, and `OPEN-PARSER-001` remain open until those contracts and their remaining dependencies are implementable.

## Evidence

- User decision on 2026-10-11: “Yes, 2 and 3 are basically two versions of the same syntax, let's allow those.”
- User required explicit parameters on representation `implements bridge` declarations and restricted semantic-value access to those callables, with errors outside the bridge or when using those values to call other functions.
- User selected P5-RESULT-01 on 2026-10-11: “Yes, mirror semantic results and allow bridge-local construction.”
- User selected P5-NUMERIC-01 on 2026-10-11: “Nearest, ties away from zero—reuse existing tie policy.”
- User clarified ordinary bridge function implementations on 2026-10-11 under DEC-BRIDGE-011, superseding the carried-forward restricted declarative body explanation.
- User confirmed full dialect-difference conversion coverage, ordinary shared/aggregate handling, and bridging-only special functionality on 2026-10-11 under DEC-BRIDGE-012.
- User's general conversion-and-call clarification was incorrectly applied to a File receiver. Their subsequent same-File clarification is recorded in DEC-BRIDGE-010; no receiver self-conversion is selected.
