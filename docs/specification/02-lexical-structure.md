# Lexical Structure

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Representation dialect, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-LEX-001`, `OPEN-LEX-002`, `OPEN-LEX-003`, `OPEN-LEX-004`, `OPEN-LEX-005`, `OPEN-DIALECT-001`, `OPEN-REPRESENTATION-001`, `OPEN-REPRESENTATION-002`, `OPEN-REPRESENTATION-003`, `OPEN-REPRESENTATION-004`, `OPEN-REPRESENTATION-006`, `OPEN-REPRESENTATION-007`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

## Purpose

Define how source text becomes tokens shared by the language dialects.

## Scope

This chapter covers source encoding, whitespace, comments, identifiers, naming forms, keywords, literals, operators, and punctuation. It does not define how tokens compose into declarations or expressions.

## Dependencies and owning references

- [Conformance and Notation](01-conformance-and-notation.md) owns specification and notation conventions.
- [Syntactic Grammar](03-syntactic-grammar.md) owns token composition and statement grammar.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns semantic meaning of literal values.
- [Keywords and Operators](appendices/keywords-and-operators.md) will provide a derived index only.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-naming-001"></a>
### Naming conventions

Naming conventions are as follows:
- Keywords and fundamental types are lowercase: `public`, `mut`, `int`.
- Variable, module, package, and resource names are snake_case: `current_file`, `advanced_math`, `renderer`, `network`.
- Structs, interfaces, projects, errors, unit dimensions, units, state members, and enum members are PascalCase: `File`, `Shape`, `GameEngine`, `FileNotFound`, `Length`, `Meter`, `Open`, `North`.
- Callable names are camelCase: `openFile`, `rotateAndMove`, `updateParticles`.
- Callable types and operations are UPPERCASE: `MAPPING`, `WITHIN`, `BEYOND`, `OPERATION`.
- Generics are single-letter UPPERCASE: `T`, `N`, `U`.

These forms are checked by the compiler. Incorrect casing requires a diagnostic: `struct particleSimulator {` and `struct Particle_Simulator {` are invalid struct names. Tooling may offer behavior-preserving automatic fixes.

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

Portable representation-dialect numeric types are kept separate from ordinary semantic code:
- sized signed integers: `i8, i16, i32, i64`
- sized unsigned integers: `u8, u16, u32, u64`
- sized floats: `f16, f32, f64`

These listed widths are required. Additional `iN`, `uN`, or `fN` widths require a later rule defining supported values of `N`.

Raw bytes, explicit encodings, pointers, addresses, layout, packing, ABI, and calling-convention vocabulary remain unavailable until their linked open items are resolved. Concrete file types and dialect-selection rules are also unresolved.

---

Related open items: [`OPEN-DIALECT-001`](appendices/open-items.md#open-dialect-001--dialect-file-selection), [`OPEN-REPRESENTATION-001`](appendices/open-items.md#open-representation-001--raw-bytes-and-explicit-encodings), [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-004`](appendices/open-items.md#open-representation-004--abi-and-calling-conventions), [`OPEN-REPRESENTATION-007`](appendices/open-items.md#open-representation-007--additional-numeric-widths).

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

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
