# Keywords and Operators

> Status: Draft<br>
> Authority: Non-normative derived reference<br>
> Canonical owners: [Lexical Structure](../02-lexical-structure.md), [Expressions and Execution](../06-expressions-and-execution.md), [Generics, Operations, and Units](../09-generics-operations-and-units.md)<br>
> Last reconciled from: phase 4 reconciled specification

[SPEC-02](../02-lexical-structure.md#reserved-words) lists all reserved words by dialect. This appendix groups selected words by use.

## Fundamental and declaration words

Established fundamental names are `bool`, `error`, `none`, `int`, `real`, and `str`. Established common declaration forms include `struct`, `enum`, `interface`, `variant`, `MAPPING`, `WITHIN`, `BEYOND`, `OPERATION`, `resource`, `unit_dimension`, `unit`, `test`, `guarantee`, `module`, `package`, `project`, and `entry`. Compiler-owned nominal contracts use `protocol`, which program code cannot declare; `register` creates a named protocol registration. Project module entries may use the `unqualified` exposure modifier. Package entry exposure uses reserved `entries` and `default` words. Representation source uses `foreign C { ... }` for the compiler-owned C ABI binding context; `C` names the profile and does not create a namespace.

Established control, ownership, and modifier words include `if`, `else`, `while`, `completed`, `broken`, `switch`, `case`, `otherwise`, `match`, `for`, `in`, `is`, `initialized`, `uninitialized`, `return`, `try`, `crash`, `assert`, `concurrent`, `task`, `lock`, `move`, `copy`, `share`, `release`, `shared`, `unique`, `mut`, `final`, `public`, and `private`.

Representation numeric type names currently established are `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`, `f16`, `f32`, and `f64`. The representation raw-storage type `byte` is established and distinct from `u8`. Explicit encodings are ordinary library contracts. `foreign`, profile name `C`, and block-local `include "header.h"` are established. The profile identifier after `foreign` supplies the block-local qualifier: `C::name` addresses a named entity or simple named type, and `C::(...)` delimits a composed C type-name using the selected profile's complete type grammar but no expression or declaration. An included header's typed C entities and object-like macros that preprocess to one accepted C constant expression are available only inside that lexical `foreign C` environment and never become ordinary Skiss vocabulary; there is no separate `import` form, no manual C-declaration form, and function-like or arbitrary macro expansion is unavailable in adapter source. Header lookup, preprocessing inputs, libraries, and link configuration come from the containing source location, project/build configuration, and selected target profile rather than additional Skiss syntax. Header declarations exclusively supply entity-level symbols, linkage, conventions, and attributes. C carriers are opaque except for accepted non-bit-field aggregate-member and checked fixed-array projections, which remain C carriers and require `to` before Skiss computation; pointers have no direct dereference or indexing. Foreign output storage reuses `mut` and initialization state; `out` is not added to the vocabulary. [SPEC-03](../03-syntactic-grammar.md#representation-and-bridge-forms) defines the declaration and adapter productions.

Additional numeric widths are deferred under [`OPEN-REPRESENTATION-007`](open-items.md#open-representation-007--additional-numeric-widths).

[DEC-PROTOCOL-003](../../design/decisions/registered-text-encoding-conversions.md) defines registered bridge text conversion through existing `to` and `register` syntax. `TextEncoding<E, S, D>` is a compiler-owned nominal protocol, with ordinary generic type arguments and accepted method names beginEncode, encodeScalar, finishEncode, beginDecode, and decodeScalar. These names introduce no new keyword or wildcard target. [SPEC-11](../11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) owns the typed contracts.

Compiler-owned lifecycle declarations use `compiler interface` for the two bridge lifecycle contracts and `ForeignMemoryHandle`. Only compiler/toolchain code may declare them; program code implements them nominally. `ForeignMemoryProvider` remains a registered `protocol`.

Compiler-owned bodyless callable declarations use `compiler KIND`; bodyless semantic-operation declarations use `compiler OPERATION`, under [DEC-COMPILER-001](../../design/decisions/compiler-owned-bodyless-callables.md). The modifier preserves ordinary invocation and the existing callable/operation categories. Plain `protocol` remains sufficient ownership marking; `compiler protocol` is not added. [SPEC-07](../07-callables-effects-and-errors.md#compiler-owned-bodyless-callables) and [SPEC-09](../09-generics-operations-and-units.md#declared-operations) own the contracts.

## Expression operators

Higher precedence binds more tightly.

| Precedence | Operator | Meaning | Associativity or note |
| ---: | --- | --- | --- |
| 15 | `()` `.` | Invocation and member or method access | Left |
| 14 | `?!` | Convert recoverable error to `crash` | Postfix |
| 13 | `^` | Exponentiation | Right |
| 12 | unary `+` `-` | Numeric unary operations | Prefix |
| 11 | `*` `/` `//` `%` | Multiplication and division family | Left |
| 10 | `+` `-` | Addition and subtraction | Left |
| 9 | `to` | Explicit compiler-understood conversion | — |
| 8 | `<` `<=` `>` `>=` `==` `!=` | Comparisons | Non-chaining initially |
| 6 | `not` | Boolean negation | Prefix |
| 5 | `and` | Short-circuit conjunction | Left |
| 4 | `or` | Short-circuit disjunction | Left |

`=` and `:=` delimit assignment and declaration statements. They are not expression operators and have no precedence or associativity.

## Structural symbols

| Symbol | Meaning |
| --- | --- |
| `\|` | Sum alternatives, domain union or higher array dimensions |
| `&` | Simultaneous requirements or domain intersection |
| `<-` | Incorporation or interface requirement |
| `?` | Bind previously unbound generic components |
| `::` | Module qualification |

`|` and `&` are not Boolean operators. Bitwise operator inventory remains deferred to representation dialect; see [`OPEN-REPRESENTATION-006`](open-items.md#open-representation-006--bitwise-operator-inventory).

The lone `_` marks a discard or ordered padding. It cannot name a binding.

Compound and in-place operators are unavailable; see [`OPEN-OPERATOR-001`](open-items.md#open-operator-001--compound-and-in-place-operators).

## Token boundaries

[SPEC-02](../02-lexical-structure.md#punctuation) defines the longest match for punctuation and comment openers. See [SPEC-03](../03-syntactic-grammar.md#diagnostics-and-ambiguity) for comparison and generic initializer examples.
