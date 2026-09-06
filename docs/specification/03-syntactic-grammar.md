# Syntactic Grammar

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-LEX-001`, `OPEN-LEX-002`, `OPEN-LEX-003`, `OPEN-PARSER-001`, `OPEN-PARSER-002`, `OPEN-ALLOCATOR-001`, `OPEN-DIALECT-001`, `OPEN-REPRESENTATION-006`, `OPEN-REPRESENTATION-007`

This chapter consolidates syntax fragments already established by authoritative sources. It does not invent missing productions or resolve ambiguities. Complete concrete grammar remains Phase 5 work.

## Purpose

Organize established token sequences into declarations, types, expressions, statements, programs, and dialect-specific forms. Feature chapters own static and execution semantics.

## Grammar status and notation

Source documents mostly provide templates and examples rather than a closed formal grammar. Forms below are a normative inventory of established surface constructs, not a complete production system. Square brackets shown in declarations can be language syntax for domains, arrays, generics, resources, or units; they are not general optionality notation.

Missing literal grammar, statement termination, source-file roots, and ambiguous parses remain linked to `OPEN-LEX-*` and `OPEN-PARSER-*` items.

## Declarations and bindings

Established declaration families include:

```text
name: Type
name: Type = expression
name := manifest_expression

[visibility] KIND<kind-parameters> name(arguments) -> result-type
struct Name { ... }
interface Name { ... }
variant Name = Type | Type
enum Name { ... }
error Name { ... }
resource name { ... }
unit_dimension Name { ... }
unit Name: Dimension { ... }
OPERATION symbol(arguments) -> result-type { ... }
test name { ... }
guarantee name(...) { ... }
module name
use name, name
package name { ... }
project Name { ... }
entry<environment> BEYOND<resources> name() { ... }
```

`KIND` is `MAPPING`, `WITHIN`, or `BEYOND`. Individual declaration rules live in chapters 4, 5, 7, and 9.

## Type forms

Established forms include fundamental type names, generic application, domains, units, arrays, sums, callable types, error domains, and state refinements:

```text
int
real<precision>
str
Name<arguments>
T d[domain]
T u[unit-expression]
T[dimensions]
T | U | none | error<ErrorName>
MAPPING(T, U) -> R
T s<state-axis: State>
?T
?T <- Interface
```

Named closed sums use `variant`. Comma-only temporary tuples are unnamed temporary aggregates:

```text
x, y
first, second, third
```

Parentheses may group a tuple expression but do not create tuple syntax.

## Expressions

Established expressions include literals, names, member access, invocation, indexing, unary and binary operations, explicit conversion, ownership actions, allocation, and temporary tuples:

```text
name
value.member
call(arguments)
array[index]
operator expression
left operator right
expression to TargetType
expression to u[unit-expression]
move expression
copy expression
share expression
@allocator { ... }
expression @allocator
expression, expression
```

Chapter 6 owns precedence and execution. Chapter 9 owns semantic `OPERATION` selection. Literal token grammar remains incomplete.

## Statements and control flow

Established statement families include blocks, bindings, initialization, assignment, callable return, ownership release, failure, refinement conditions, and structured control flow:

```text
{ statements }
name: Type = expression
target = expression
return expression
release expression
try expression
crash
crash expression
assert condition

if condition { ... } else { ... }
while condition { ... } completed { ... } broken { ... }
switch expression { case ... }
match expression { case Type ... }
for binding in domain { ... } completed { ... } broken { ... }
```

`is` and `in` are refinement conditions only where a control-flow form establishes semantic constraints. They are not general Boolean operators.

## Callable forms

Named declarations, anonymous callable literals, and callable types use related shapes:

```text
MAPPING name(x: int) -> int { ... }
MAPPING(x: int) -> int { ... }
MAPPING(int) -> int
```

Callable literals do not imply hidden lexical capture. Unqualified parameters provide temporary access; ownership-qualified parameters receive persistent authority under chapter 8 rules.

## Ownership and allocator forms

Established modifiers and actions include `shared`, `mut`, `final`, `unique` in parameter contracts, `move`, `copy`, `share`, and `release`. Allocator context uses `@`:

```text
shared mut value: T
WITHIN consume(unique value: T)
move value
copy value
share value
release value
@allocator { ... }
expression @allocator
```

## Concurrency forms

Established concurrency syntax includes bounded scopes, tasks, task domains, result binding, and synchronization regions:

```text
concurrent {
    task result: T = work()
}

concurrent {
    task(i in [0, N)) results[i] = work(i)
}

lock value {
    ...
}
```

Task-domain parentheses and nested `lock` regions are established syntax. Failure, cancellation, cleanup, ordering, reentrancy, safety, and deadlock semantics remain open where linked from chapter 10.

## Representation and bridge forms

Sources establish representation-dialect concepts and explicit bridge behavior but do not yet establish complete raw-storage, pointer, layout, packing, ABI, or host-mapping syntax. No placeholder production is introduced here. Chapter 11 records established boundary semantics and related open items.

## Diagnostics and ambiguity

Known invalid forms remain invalid where source rules say so. Exact parser recovery and wording are implementation-defined. Any source form with multiple plausible parses remains provisional and linked to [`OPEN-PARSER-002`](appendices/open-items.md#open-parser-002--parsing-ambiguities) rather than silently resolved.

## Migration state

All syntax-v2 sections are reconciled in their owning feature chapters and indexed here as recorded by the [source map](appendices/source-map.md). This chapter remains **Draft** until complete lexical and concrete grammar work closes parser blockers.
