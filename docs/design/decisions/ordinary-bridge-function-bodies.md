# DEC-BRIDGE-011 — Ordinary bridge function implementations

- **Status:** Accepted clarification; supersedes the restricted declarative body model
- **Date:** 2026-10-11

## Context

DEC-BRIDGE-003 introduced a restricted declarative mapping body. DEC-BRIDGE-009 subsequently selected ordinary-looking conversions, bindings, calls, and result construction, but retained that earlier restriction in its written explanation. The assistant therefore asked whether success/error branches required special permission under P5-MAPPING-02. The user clarified that bridge bodies are ordinary function implementations, not a separate kind of executable body.

## Decision

An `implements bridge` callable has an ordinary function or method implementation body. It uses the same statement and expression grammar and execution rules as other callable bodies. Bindings, assignment, mutation, conditions, refinement branches, loops, calls, returns, and error handling are available wherever the callable's kind, operand types, access, initialization, ownership, and lifetime contracts permit them. There is no bridge-specific whitelist or straight-line/exhaustive-branch-only body restriction.

Its explicitly declared semantic-facing parameters are typed values in that bridge-local scope, not symbolic-only endpoints. Existing expressions use their ordinary type rules within that scope, subject to the independently accepted dialect, forwarding, and escape constraints. This creates no general semantic-type availability outside bridge implementations.

Ordinary lexical scope, declaration order, evaluation order, materialization, return, error propagation, and cleanup apply. The compiler performs ordinary checking and lowering; it does not execute a separate declarative mapping graph or reschedule source operations under a special bridge rule. Behaviour-preserving implementation optimizations retain their normal freedom.

The body itself implements the named semantic function or method. A separate native helper is optional, exactly as for other function implementations. The bridge does not require a helper function, wrapper identity, mapping catalogue, or extra `map`/`call`/`using` clauses.

Explicit conversions, ordinary code, and result construction express any required N:M correspondence. Whole-boundary verification remains required, but it is verification of an ordinary implementation and its declared boundary contracts.

The user subsequently reaffirmed that this extends to ordinary function declarations, typing, qualification, visibility, overload/generic, and contract checking, not only body syntax. [DEC-BRIDGE-012](dialect-difference-conversion-coverage.md) confines bridge-specific permissions to actual crossing needs and confirms complete dialect-difference conversion coverage, shared-type pass-through, and ordinary aggregate handling. Specification assembly reuses existing callable rules.

## Preserved boundary contracts

- The explicit semantic declaration and linked representation implementation describe one function, method, or bridged type under DEC-BRIDGE-010.
- The implementation explicitly writes its semantic-facing parameters and results under DEC-BRIDGE-009.
- Semantic-only values remain privileged to the bridge context. They cannot escape into ordinary representation storage or be forwarded directly into other callables contrary to the accepted dialect restrictions. Shared and representation values follow their ordinary rules.
- Actual cross-type conversions remain explicit and compiler-understood; ordinary body grammar introduces neither implicit conversions nor general nominal `to` dispatch.
- Logical conversions still require static proof of totality from the source's established guarantees. No implicit runtime validity test or undeclared `BadConversion` is added. Ordinary explicit validation/refinement in representation-side code may establish facts before conversion; it need not be moved to a separate helper merely because this body implements a bridge.
- Publication must establish the declared semantic result, guarantees, ownership, lifetime, and cleanup obligations. Operational failure uses only declared ordinary error alternatives.
- Callable effects, MAPPING totality, foreign-boundary rules, and the fixed compiler-owned lifecycle contracts remain unchanged.

## Supersession and remaining work

This supersedes DEC-BRIDGE-003's restricted declarative executable-body model, symbolic-endpoint-only interpretation of body expressions, special dependency scheduling, and proposed mapping-clause grammar. It supersedes the same carried-forward restrictions in DEC-BRIDGE-009 and the selected-form explanations in PROP-BRIDGE-002/003. Those records remain historical evidence; their accepted declaration vocabulary, explicit linkage, component conversions, and result construction remain in force.

P5-MAPPING-02 is resolved by this clarification, not by selecting either of its proposed restricted subsets. Ordinary function-body grammar and control-flow permissions are no longer bridge-specific open questions. DEC-BRIDGE-012 also settles conversion coverage and ordinary callable-rule reuse. `OPEN-BRIDGE-001`, `OPEN-BRIDGE-002`, and `OPEN-PARSER-001` remain open pending complete written conversion cases, declaration/reference productions using ordinary rules, and boundary validation.

## Evidence

- User clarification on 2026-10-11: "bridge bodies are just function implementations" and "if normal functions can do it, why would bridge implementaitons not be able to?"
- [DEC-BRIDGE-003 historical declarative body model](declarative-bridge-mapping.md)
- [DEC-BRIDGE-009 semantic-facing signatures and bridge-local values](bridge-local-semantic-parameters.md)
- [DEC-BRIDGE-010 one bridged entity identity](bridged-object-identity-and-receivers.md)
- [SPEC-06 ordinary execution](../../specification/06-expressions-and-execution.md)
- [SPEC-07 ordinary callable contracts](../../specification/07-callables-effects-and-errors.md)
- [SPEC-11 ordinary bridge implementation bodies](../../specification/11-representation-dialect-and-bridge.md#ordinary-bridge-implementation-bodies)
