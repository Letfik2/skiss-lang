# Lexical Structure

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Representation dialect<br>
> Last reconciled from: Not reconciled — phase 3 mechanical migration complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-LEX-001`, `OPEN-LEX-002`, `OPEN-LEX-003`, `OPEN-LEX-004`, `OPEN-LEX-005`, `OPEN-REPRESENTATION-001`, `OPEN-REPRESENTATION-002`, `OPEN-REPRESENTATION-003`, `OPEN-REPRESENTATION-004`, `OPEN-REPRESENTATION-006`

This document contains mechanically migrated source material. Phase 4 reconciliation and normalization remain pending.

## Purpose

Define how source text becomes tokens shared by the language dialects.

## Scope

This chapter will cover source encoding, whitespace, comments, identifiers, naming forms, keywords, literals, operators, and punctuation. It will not define how tokens compose into declarations or expressions.

## Dependencies and owning references

- [Conformance and Notation](01-conformance-and-notation.md) owns specification and notation conventions.
- [Syntactic Grammar](03-syntactic-grammar.md) owns token composition and statement grammar.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns semantic meaning of literal values.
- [Keywords and Operators](appendices/keywords-and-operators.md) will provide a derived index only.

## Mechanically migrated material

Material below preserves established rules and explanations from current authoritative sources. Source-to-destination traceability lives only in the [source map](appendices/source-map.md). Reconciliation, deduplication, and completeness work remain for later phases.

<a id="migrated-src-syn-naming-001"></a>
### Naming conventions

Naming conventions are as follows:
- Keywords and fundamental types are lowercase: `public`, `mut`, `int`.
- Variable and resource names are snake_case: `current_file`, `network`, `new_position`.
- Structs, interfaces, state members, and enum members are PascalCase: `File`, `Shape`, `Entity`, `ParticleSimulation`, `North`, `Open`.
- Callable names are camelCase: `openFile`, `rotateAndMove`, `updateParticles`.
- Callable types and operations are UPPERCASE: `MAPPING`, `WITHIN`, `BEYOND`, `OPERATION`.
- Generics are single-letter UPPERCASE: `T`, `N`, `U`.

These are checked by the compiler. Incorrect casing is a compile error by default: `struct particleSimulator {` and `struct Particle_Simulator {` would claim `incorrect struct name`. Tooling could provide automatic fixes.

---

<a id="migrated-src-syn-keywords-001"></a>
### Foundational keywords

Fundamental semantic types:
- boolean: `bool`
- error: `error`
- none: `none`
- integer: `int`
- real value: `real`
- string: `str`

Core type/declaration forms include `struct`, `enum`, `interface`, and `variant`.

Representation-dialect numeric types are kept separate from ordinary semantic code:
- sized signed integers: `i8, i16, i32, i64`
- sized unsigned integers: `u8, u16, u32, u64`
- sized floats: `f16, f32, f64`

Further representation-dialect vocabulary remains deferred:
- raw bytes and explicit encodings: `TODO`
- raw pointers and addresses: `TODO`
- explicit alignment/layout/packing: `TODO`
- ABI and calling-convention types: `TODO`

---

Related open items: [`OPEN-REPRESENTATION-001`](appendices/open-items.md#open-representation-001--raw-bytes-and-explicit-encodings), [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-004`](appendices/open-items.md#open-representation-004--abi-and-calling-conventions).

<a id="migrated-src-syn-comments-001"></a>
### Comments

Single-line comments use `--`. Block comments use `/* ... */`.

```text
-- single-line comment

/*
    block comment
*/
```

`//` is not a comment marker; it is the Euclidean integer-division operator.

Exact lexical details not yet settled include numeric-literal grammar, string escaping, statement/newline termination rules, and whether block comments nest.

---

Related open items: [`OPEN-LEX-001`](appendices/open-items.md#open-lex-001--numeric-literal-grammar), [`OPEN-LEX-002`](appendices/open-items.md#open-lex-002--string-escaping-and-literal-grammar), [`OPEN-LEX-003`](appendices/open-items.md#open-lex-003--statement-and-newline-termination), [`OPEN-LEX-004`](appendices/open-items.md#open-lex-004--nested-block-comments).

## Migration state

All authoritative source-map rows owned by this chapter have been mechanically migrated. Chapter remains **Draft** until Phase 4 reconciliation and later implementation-blocker closure.
