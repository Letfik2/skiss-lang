# Grammar Summary

> Status: Draft<br>
> Authority: Non-normative derived reference<br>
> Canonical owner: [Syntactic Grammar](../03-syntactic-grammar.md)<br>
> Last reconciled from: phase 4 reconciled specification

This appendix indexes established syntax fragments without creating or completing grammar rules. `OPEN-LEX-*` and `OPEN-PARSER-*` items still prevent a complete grammar.

## Established syntax inventory

- [Declarations and bindings](../03-syntactic-grammar.md#declarations-and-bindings)
- [Type forms](../03-syntactic-grammar.md#type-forms)
- [Expressions](../03-syntactic-grammar.md#expressions)
- [Statements and control flow](../03-syntactic-grammar.md#statements-and-control-flow)
- [Callable forms](../03-syntactic-grammar.md#callable-forms)
- [Ownership and allocator forms](../03-syntactic-grammar.md#ownership-and-allocator-forms)
- [Concurrency forms](../03-syntactic-grammar.md#concurrency-forms)
- [Representation and bridge forms](../03-syntactic-grammar.md#representation-and-bridge-forms)

## Incomplete areas

- Numeric and string literal productions
- Source-file and compilation-unit roots
- Dialect file selection
- Statement and newline termination
- Complete declaration, type, expression, and statement productions
- Precedence integration with non-expression structural symbols
- Representation-dialect and bridge forms
- Allocator construction and declaration forms
- Ambiguity resolution and parser diagnostics

Canonical gaps: [`OPEN-LEX-001`](open-items.md#open-lex-001--numeric-literal-grammar), [`OPEN-LEX-002`](open-items.md#open-lex-002--string-escaping-and-literal-grammar), [`OPEN-LEX-003`](open-items.md#open-lex-003--statement-and-newline-termination), [`OPEN-PARSER-001`](open-items.md#open-parser-001--complete-concrete-grammar), [`OPEN-PARSER-002`](open-items.md#open-parser-002--parsing-ambiguities), [`OPEN-DIALECT-001`](open-items.md#open-dialect-001--dialect-file-selection), and [`OPEN-ALLOCATOR-001`](open-items.md#open-allocator-001--allocator-construction-contract).
