# Lexical Structure

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Representation dialect, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-REPRESENTATION-006`, `OPEN-REPRESENTATION-007`

## Purpose

Define how source text becomes tokens shared by the language dialects.

## Scope

This chapter covers source encoding, whitespace, comments, identifiers, naming forms, keywords, literals, operators, and punctuation. It does not define how tokens compose into declarations or expressions.

## Dependencies and owning references

- [Conformance and Notation](01-conformance-and-notation.md) owns specification and notation conventions.
- [Syntactic Grammar](03-syntactic-grammar.md) owns token composition and statement grammar.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns semantic meaning of literal values.
- [Keywords and Operators](appendices/keywords-and-operators.md) provides a derived index.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

### Source encoding and identifiers

Source files use UTF-8. An optional UTF-8 byte-order mark is accepted only at the start of a file and is ignored. Invalid UTF-8 elsewhere requires a diagnostic.

LF and CRLF are accepted and each becomes one logical newline. A bare CR requires a diagnostic. Comments and string-literal contents may contain Unicode text, but identifiers are restricted to ASCII characters and therefore require no Unicode normalization for identity comparison.

An identifier has the lexical form `[A-Za-z_][A-Za-z0-9_]*`. Category-specific naming conventions are checked after tokenization. The lone token `_` is used for discard and [ordered padding](03-syntactic-grammar.md#dialect-roots-and-ordered-layout). It cannot name a binding or supply a value.

### Numeric literal forms

Numeric literals have these lexical forms, where `D` is a decimal digit and exponent signs belong to the literal token:

```text
decimal       = D+ ("." D+)? (("e" | "E") ("+" | "-")? D+)?
binary        = "0b" ("0" | "1")+
octal         = "0o" ("0" ... "7")+
hexadecimal   = "0x" hexadecimal-digit+
```

Hexadecimal digits `a` through `f` may use either case. A leading digit is required before a decimal point and at least one digit is required after it, so `.5` and `1.` are invalid. Every exponent requires at least one exponent digit. Mid-number separators are not supported. A leading value sign is always a unary operator rather than part of the literal token.

Literal spelling does not determine semantic `int` versus `real` type. A numeric literal denotes an exact mathematical value and gains type from its context or, in representation-dialect source, an explicit suffix. Thus `42` is valid for either semantic numeric type when its context admits that value; spelling a decimal point is not an implicit request for `real`.

Representation suffixes attach directly to a literal. The currently required integer suffixes are `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, and `u64`; required floating suffixes are `f16`, `f32`, and `f64`. Decimal forms may use any representation numeric suffix. Binary, octal, and hexadecimal forms may use only integer suffixes, avoiding ambiguity between hexadecimal digits and floating suffixes. An unsuffixed base-prefixed value may still gain a floating type from context.

A suffix determines type even when lexical shape might suggest another conventional category: `42f32` is valid, as is `42.0i32`. The exact value must belong to the selected type; a fractional value cannot inhabit an integer type, and an out-of-range suffixed literal requires a compile-time diagnostic. Additional representation numeric types remain deferred under [`OPEN-REPRESENTATION-007`](appendices/open-items.md#open-representation-007--additional-numeric-widths).

A base prefix without a following valid digit, an incomplete fraction or exponent, an invalid digit in a base-prefixed literal, an unsupported or incompatible suffix, or an identifier-continuation character immediately following the recognized literal and suffix requires a malformed-numeric-literal diagnostic rather than tokenization as adjacent valid tokens.

### String literal forms

String literals use escaped double-quoted form only: `"..."`. Raw and multiline string forms are not supported. An unescaped logical newline cannot occur within a string literal.

The escape inventory is:

```text
\"  \\  \0  \n  \r  \t  \u{H...}
```

`H...` contains one through six hexadecimal digits. Its value must be a Unicode scalar value: surrogate code points and values above `U+10FFFF` require a diagnostic. Any unknown, incomplete, or malformed escape requires a diagnostic. An unescaped `"`, unescaped control character, logical newline, or end of file before the closing `"` requires a diagnostic. Decoding produces the corresponding canonical Unicode `str` value.

<a id="migrated-src-syn-naming-001"></a>
### Naming conventions

Naming conventions are as follows:
- Keywords use lowercase except for the callable kinds and `OPERATION`.
- Variable, module, package, and resource names are snake_case: `current_file`, `advanced_math`, `renderer`, `network`.
- Structs, interfaces, compiler-owned protocols, projects, errors, unit dimensions, units, state members, and enum members are PascalCase: `File`, `Shape`, `Allocator`, `GameEngine`, `FileNotFound`, `Length`, `Meter`, `Open`, `North`.
- Callable names are camelCase: `openFile`, `rotateAndMove`, `updateParticles`.
- Callable types and operations are UPPERCASE: `MAPPING`, `WITHIN`, `BEYOND`, `OPERATION`.
- Each generic type or value parameter has exactly one uppercase ASCII letter, such as `T`, `N` or `U`. Apply this rule to explicit parameters and inline generic bindings. `struct Map<K, V>` and `?T` are valid. Reject `struct Map<Key, V>` and `?TT`.

These forms are checked by the compiler. Incorrect casing requires a diagnostic: `struct particleSimulator {` and `struct Particle_Simulator {` are invalid struct names. Tooling may offer behavior-preserving automatic fixes.

---

<a id="migrated-src-syn-keywords-001"></a>
### Reserved words

Reserve each keyword throughout every file of its dialect, including local bindings, fields, qualifiers and declarations. Match the entire word with exact case. Reject `default: bool` and `compiler: bool` even outside configuration and compiler declarations. `default_value` remains a valid name. Configuration files reserve the common set.

| Source | Reserved words |
| --- | --- |
| Common | `BEYOND` `MAPPING` `OPERATION` `WITHIN` `allows` `and` `assert` `at` `axiom` `base` `bool` `break` `bridge` `broken` `by` `case` `compiler` `completed` `concurrent` `continue` `copy` `crash` `d` `default` `derived` `description` `diff` `else` `entries` `enum` `error` `fallback` `fallible` `false` `final` `for` `guarantee` `if` `in` `inf` `infallible` `initialized` `interface` `is` `lock` `match` `module` `modules` `move` `mut` `nonconcurrent` `none` `not` `or` `otherwise` `package` `packages` `private` `project` `protocol` `public` `register` `release` `resource` `return` `s` `share` `shared` `states` `struct` `switch` `symbol` `task` `test` `tests` `this` `to` `true` `try` `u` `unconstructable` `uncopyable` `uninitialized` `unique` `unit` `unit_dimension` `unqualified` `unsupported` `use` `variant` `while` |
| Semantic | `entry` `int` `real` `str` |
| Representation | `byte` `f16` `f32` `f64` `foreign` `i16` `i32` `i64` `i8` `implements` `include` `ordered` `u16` `u32` `u64` `u8` |

Apply the semantic type vocabulary in the semantic-facing parts of a representation bridge. For example, `str` denotes the semantic type there. `ordered` is reserved throughout representation source but may name a semantic variable. `bridge` occurs in both dialects.

A fixed keyword in a production cannot be used as an ordinary identifier. The [grammar](03-syntactic-grammar.md#signatures-and-implementations) admits the required hook spellings `copy` and `release` in their contract positions. Unit symbols such as `s` in `u[s]` have their own production. Compiler-owned names such as `Allocator`, the ABI profile name `C` and names supplied by C headers are distinct from language keywords.

### Foundational keywords

Fundamental semantic types:
- boolean: `bool`
- error: `error`
- none: `none`
- integer: `int`
- real value: `real`
- string: `str`

Core type/declaration forms include `struct`, `enum`, `interface`, and `variant`. Compiler-owned contracts use `protocol`; program code may implement but cannot declare them. `register` creates a named protocol registration and requires the protocol type after `:`.

The accepted declaration modifier `compiler` marks privileged `compiler interface` contracts and compiler-owned bodyless callable or OPERATION declarations. Plain `protocol` already identifies compiler ownership and requires no modifier. Invocation and callable types do not include this declaration marker. Only compiler/toolchain-owned declarations may introduce the marked entities. [Declaration productions](03-syntactic-grammar.md#callable-forms) specify its position. [DEC-COMPILER-001](../design/decisions/compiler-owned-bodyless-callables.md) records the selected declaration convention.

`unqualified` is a project-module-table modifier controlling import exposure.

`entries` and `default` declare package entry exposure and its default entry.

`::` is the module-qualification token; `.` remains member and method access.

Portable representation-dialect numeric types are kept separate from ordinary semantic code:
- sized signed integers: `i8, i16, i32, i64`
- sized unsigned integers: `u8, u16, u32, u64`
- sized floats: `f16, f32, f64`

These listed widths are required. Additional `iN`, `uN`, or `fN` widths require a later rule defining supported values of `N`.

[SPEC-11](11-representation-dialect-and-bridge.md) defines representation vocabulary, including `byte`, `ordered`, `foreign C`, `include` and sealed C carriers. Access to C names requires the originating foreign environment. These forms introduce no general-purpose pointer or address type.

---

Related registry entries: [`OPEN-REPRESENTATION-002`](appendices/open-items.md#open-representation-002--raw-pointers-and-addresses), [`OPEN-REPRESENTATION-003`](appendices/open-items.md#open-representation-003--alignment-layout-and-packing), [`OPEN-REPRESENTATION-004`](appendices/open-items.md#open-representation-004--abi-and-calling-conventions), [`OPEN-REPRESENTATION-007`](appendices/open-items.md#open-representation-007--additional-numeric-widths).

<a id="migrated-src-syn-comments-001"></a>
### Punctuation

At each punctuation position in Skiss source, take the longest matching token or comment opener. Diagnose an unrecognized character if no rule matches. The parser cannot split a token to make a production succeed. Whitespace can separate two intended tokens. This rule does not change numeric literal scanning, string contents or the C type-name grammar.

The [grammar](03-syntactic-grammar.md#grammar-status-and-notation) uses the single-character tokens `(`, `)`, `[`, `]`, `{`, `}`, `,`, `;`, `.`, `:`, `@`, `?`, `=`, `<`, `>`, `+`, `-`, `*`, `/`, `%`, `^`, `&` and `|`. The compound tokens are `::`, `:=`, `<-`, `->`, `<=`, `>=`, `==`, `!=`, `//` and `?!`. A compound token requires adjacent characters. Spaces, tabs and comments separate tokens. Apply the logical newline rules separately.

Outside strings and comments, `--` and `/*` begin comments. Write `x - -1` for subtraction of a negative operand. The sequence `>>` consists of two closing tokens in `List<List<T>>`. Adjacent bars in an array literal remain individual bars. Apply the target C grammar inside a [composed C type-name](03-syntactic-grammar.md#foreign-blocks-and-carrier-syntax).

For example, `x<-1` contains the incorporation token `<-`. Write `x < -1` to compare with negative one. Likewise `List<int>=other` contains `>=`. Write `List<int> = other` to close the type arguments before assignment. In contrast, `x>=1` is a comparison and needs no spaces.

### Comments

Single-line comments use `--`. Block comments use `/* ... */`.

```text
-- single-line comment

/*
    block comment
*/
```

`//` is not a comment marker; it is the Euclidean integer-division operator.

Single-line comments extend from `--` to the next logical newline or end of file. The newline is not part of the comment and remains available for statement termination.

Block comments do not nest. After `/*`, the first subsequent `*/` closes the comment; another `/*` within the comment has no nesting effect. End of file before the closing delimiter requires an unterminated-block-comment diagnostic.

Logical newlines occurring inside a block comment remain logical newlines for statement termination. Removing comment contents therefore preserves source line structure.

### Statement and newline termination

A logical newline is significant and may terminate a statement. Semicolons are not supported as statement separators or terminators.

A newline terminates a statement only when the tokens before it form a complete statement under chapter 3 grammar. A newline does not terminate while inside parentheses or square brackets, or after a token that syntactically requires a continuation, such as an infix operator, comma, member-access dot, assignment operator, declaration colon, or return-type arrow. Braces delimit statement-containing regions and do not suppress newlines within those regions.

Newlines preserved within block comments participate in this rule exactly like newlines outside comments.

A complete final statement or declaration may end immediately before a closing brace or end of file without a newline. [SPEC-03](03-syntactic-grammar.md#significant-newlines) defines how the parser recognizes the boundary without consuming the closing delimiter.

## Migration state

All authoritative source-map rows owned by this chapter are reconciled.
