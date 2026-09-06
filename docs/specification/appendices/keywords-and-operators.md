# Keywords and Operators

> Status: Draft<br>
> Authority: Non-normative derived reference<br>
> Canonical owners: [Lexical Structure](../02-lexical-structure.md), [Expressions and Execution](../06-expressions-and-execution.md), [Generics, Operations, and Units](../09-generics-operations-and-units.md)<br>
> Last reconciled from: phase 4 reconciled specification

This appendix derives its inventory from owning chapters. It does not reserve unlisted words or define missing lexical rules.

## Fundamental and declaration words

Established fundamental names are `bool`, `error`, `none`, `int`, `real`, and `str`. Established common declaration forms include `struct`, `enum`, `interface`, `variant`, `MAPPING`, `WITHIN`, `BEYOND`, `OPERATION`, `resource`, `unit_dimension`, `unit`, `test`, `guarantee`, `module`, `package`, `project`, and `entry`.

Established control, ownership, and modifier words include `if`, `else`, `while`, `completed`, `broken`, `switch`, `case`, `otherwise`, `match`, `for`, `in`, `is`, `return`, `try`, `crash`, `assert`, `concurrent`, `task`, `lock`, `move`, `copy`, `share`, `release`, `shared`, `unique`, `mut`, `final`, `public`, and `private`.

Representation numeric type names currently established are `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`, `f16`, `f32`, and `f64`. Raw-storage, pointer, layout, packing, ABI, and calling-convention vocabulary remains open.

Additional numeric widths are deferred under [`OPEN-REPRESENTATION-007`](open-items.md#open-representation-007--additional-numeric-widths).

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
| 2 | `=` | Assignment or typed initialization | Right |
| 2 | `:=` | Manifest declaration and initialization | Right |

## Structural symbols

| Symbol | Meaning |
| --- | --- |
| `|` | Sum alternatives or domain union |
| `&` | Simultaneous requirements or domain intersection |
| `<-` | Incorporation or interface requirement |
| `?` | Bind previously unbound generic components |

`|` and `&` are not Boolean operators. Bitwise operator inventory remains deferred to representation dialect; see [`OPEN-REPRESENTATION-006`](open-items.md#open-representation-006--bitwise-operator-inventory).

Compound and in-place operators are unavailable; see [`OPEN-OPERATOR-001`](open-items.md#open-operator-001--compound-and-in-place-operators).

## Lexical gaps

Reservation policy, punctuation completeness, longest-match behavior, and malformed-token handling remain Draft with chapter 2 and parser open items.
