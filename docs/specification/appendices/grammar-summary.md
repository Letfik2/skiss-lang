# Grammar Summary

> Status: Draft<br>
> Authority: Non-normative derived reference<br>
> Canonical owner: [Syntactic Grammar](../03-syntactic-grammar.md)<br>
> Last reconciled from: SPEC-03 production inventory

This appendix indexes established syntax without defining grammar rules.

## Established syntax inventory

- [Source files and statement boundaries](../03-syntactic-grammar.md#source-files-and-statement-boundaries)
- [Declarations and bindings](../03-syntactic-grammar.md#declarations-and-bindings)
- [Type forms](../03-syntactic-grammar.md#type-forms)
- [Expressions](../03-syntactic-grammar.md#expressions)
- [Statements and control flow](../03-syntactic-grammar.md#statements-and-control-flow)
- [Callable forms](../03-syntactic-grammar.md#callable-forms)
- Compiler-owned bodyless declarations: `compiler KIND ...` and `compiler OPERATION ...`; compiler-owned interface contracts: `compiler interface ...`; plain `protocol` retains implicit compiler ownership. [Chapter 3](../03-syntactic-grammar.md#callable-forms) indexes [DEC-COMPILER-001](../../design/decisions/compiler-owned-bodyless-callables.md).
- [Ownership and allocator forms](../03-syntactic-grammar.md#ownership-and-allocator-forms)
- [Concurrency forms](../03-syntactic-grammar.md#concurrency-forms)
- [Representation and bridge forms](../03-syntactic-grammar.md#representation-and-bridge-forms)

<a id="incomplete-areas"></a>
## Grammar checks

- [Unit and dimension expressions](../03-syntactic-grammar.md#domains-and-quantities) distinguish powers from products and quotients.
- [Nested callable types](../03-syntactic-grammar.md#nested-callable-types) distinguish parameter commas from result commas.
- [Diagnostic cases](../03-syntactic-grammar.md#diagnostics-and-ambiguity) cover token boundaries and iteration syntax.
- [Dialect checks](../03-syntactic-grammar.md#dialect-checks) exercise both source roots and static restrictions.
