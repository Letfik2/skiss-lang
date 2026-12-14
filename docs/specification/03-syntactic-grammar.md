# Syntactic Grammar

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-REPRESENTATION-006`, `OPEN-REPRESENTATION-007`

Start at `compilation-unit`. The [diagnostic rules](#diagnostics-and-ambiguity) identify checks that depend on the enclosing context.

## Purpose

Organize established token sequences into declarations, types, expressions, statements, programs, and dialect-specific forms. Feature chapters own static and execution semantics.

## Grammar status and notation

Production blocks define the assembled grammar. Examples illustrate the productions. Square brackets in source mark array dimensions, indexing, domain bounds or units. Angle brackets delimit explicit generic parameters and arguments. Other uses, such as resource bounds, follow their enclosing productions.

In production blocks, `=` defines a rule, quoted text denotes a terminal, juxtaposition means sequence and `|` separates alternatives. Parentheses group terms. Postfix `?`, `*` and `+` mean optional, zero or more, and one or more respectively. These conventions apply to productions only.

## Source files and statement boundaries

Select the parser root before reading declarations. Under [SPEC-11](11-representation-dialect-and-bridge.md#representation-layer-and-dialect-boundary), `.skiss` selects semantic source and `.rskiss` selects representation source. A tool may classify an otherwise unrecognized input. Neither a tool override nor an in-source declaration can change a recognized extension. Each file has one dialect throughout.

### Source tokens

Use [SPEC-02](02-lexical-structure.md#source-encoding-and-identifiers) for UTF-8 decoding, initial BOM handling, identifiers and logical newlines. The following terminals use its [numeric](02-lexical-structure.md#numeric-literal-forms) and [string](02-lexical-structure.md#string-literal-forms) token rules.

```text
identifier         = IDENTIFIER
numeric-literal    = DECIMAL | BINARY | OCTAL | HEXADECIMAL
string-literal     = STRING
```

The numeric terminals include any permitted attached suffix. Only representation source permits representation suffixes. A leading sign is a separate operator. An exponent sign stays in the decimal token. Reject malformed literals during tokenization. A lone `_` cannot match `identifier`. Exclude [reserved words](02-lexical-structure.md#reserved-words) from `IDENTIFIER` in the applicable dialect.

### Compilation units and file roots

Parse each file as one compilation unit. A module source file uses the root selected by its dialect. Project and package declarations belong in configuration files separate from module source. Configuration uses the common lexical rules. No third source dialect or filename extension is introduced.

```text
compilation-unit     = source-file | configuration-file
source-file          = semantic-file | representation-file
semantic-file        = module-header (semantic-item END)* EOF
representation-file  = module-header (representation-item END)* EOF
module-header        = module-declaration END (use-declaration END)*
semantic-item        = shared-declaration | entry-declaration | bridge-contract
representation-item  = shared-declaration | representation-declaration
configuration-file   = ((project-declaration | package-declaration) END)+ EOF
```

The first declaration in each module file must be its sole `module` declaration. All `use` declarations follow it before the first module item. Comments and blank lines may precede or separate declarations. Another file cannot supply a missing header. The item alternatives refer to the top-level forms in the declaration, callable and dialect sections below. They exclude local statements and configuration declarations.

### File-level declarations

Every file contributing to a module declares its module explicitly. Resolve module membership, aliases and dependency closure under [SPEC-04](04-names-modules-and-programs.md#projects-packages-and-modules). The following productions describe individual declarations and configuration items.

```text
module-declaration = "module" identifier
use-declaration    = "use" identifier ("," identifier)*
module-binding     = "unqualified"? (identifier "=")? identifier "at" string-literal
entry-reference    = "default"? identifier "::" identifier

project-declaration = "project" identifier "{" (project-item END)* "}"
project-item        = packages-block | modules-block | tests-block
packages-block      = "packages" "{" (identifier END)* "}"
modules-block       = "modules" "{" (module-binding END)* "}"
tests-block         = "tests" "{" (identifier END)* "}"
package-declaration = "package" identifier "{" (package-item END)* "}"
package-item        = identifier | entries-block | tests-block
entries-block       = "entries" "{" (entry-reference END)+ "}"
```

A project lists package names in `packages` and module bindings in `modules`. A package lists root module aliases and exactly one nonempty `entries` block of entry references. At most one reference may carry `default`. The identifiers in each reference select a module alias and an entry in that module. A project or package may list integration tests in `tests`. An [entry declaration](04-names-modules-and-programs.md#program-entry-syntax-and-boundary) is a top-level semantic callable. An entry reference cannot declare a callable.

Shared declarations are available in either dialect. A semantic file may declare a bridge contract. Reject `foreign C`, `ordered<N> struct` and `implements bridge` in semantic source. Reject a semantic bridge contract in representation source.

### Significant newlines

Apply [SPEC-02 termination](02-lexical-structure.md#statement-and-newline-termination) to the current declaration or statement. At a logical newline, end a complete item unless inside parentheses or square brackets. Continue an incomplete item when the grammar requires more tokens. Braces alone do not suppress termination within their contents. Blank and comment-only lines introduce no statements. A semicolon cannot separate statements.

`END` marks one completed item boundary. A terminating logical newline supplies it. Immediately before a matching `}` or end of file, a complete final item also receives `END` if it has not already ended. This leaves the brace or `EOF` for the enclosing production. Apply the same rule to statements and configuration list items. An incomplete expression or a missing closing delimiter still requires a diagnostic.

For example, consider these local declarations in a semantic callable.

```text
first: int = 1 -- complete
second: int = first +
    2
third: int = second /* comment
    continues */ fourth: int = 4
```

The line comment preserves the newline after `1`. The infix `+` requires a right operand, so the next newline continues the expression through `2`. The newline inside the block comment ends the complete declaration of `third`. The first token after the closing comment starts `fourth`. The fragment therefore contains four declarations.

### File and boundary checks

Parse the following as a complete `.skiss` file with no newline after the final brace.

```text
module answers
use math,
    geometry
MAPPING answer() -> int { return 42 }
```

The newline after `answers` ends the module declaration. The comma keeps the import list open until the newline after `geometry`. The closing brace ends `return 42` and closes the body. End of file ends the callable declaration. Replacing `42` with `42 +` leaves an incomplete expression and fails.

- Reject a leading `use`, a second `module` or a `use` after the callable in either source dialect.
- Reject a `foreign C` block in the semantic file even after a valid header. The representation root admits this block in a `.rskiss` file.
- In a configuration file, `entries { default answers::run }` can occur inside a package. The closing brace ends the reference. SPEC-04 must still verify that `run` is a reachable entry. The ordinary `answer` callable above cannot serve as one.
- Reject a package declaration appended to the module file or a module header in a configuration file.

## Declarations and bindings

The module roots admit the following shared families. Dialect availability and compiler ownership are checked in the enclosing context. Callable, operation, registration and block productions belong to their respective sections.

```text
shared-declaration = module-binding-declaration | struct-declaration
                   | interface-declaration | protocol-declaration
                   | variant-declaration | enum-declaration | error-declaration
                   | resource-declaration | dimension-declaration | unit-declaration
                   | guarantee-declaration | test-declaration
                   | callable-declaration | operation-declaration | registration
visibility         = "public" | "private"
write-limit        = "<" ("public" | "module" | "private") ">"
binding-modifiers  = "shared"? "mut"? "final"?
member-modifiers   = visibility? "shared"? ("mut" write-limit?)? "final"?
typed-binding      = identifier ":" type
module-binding-declaration = member-modifiers typed-binding ("=" expression)?
local-binding      = binding-modifiers (typed-binding ("=" expression)?
                   | identifier ":=" manifest-expression)
manifest-expression = expression
```

The project table's `module-binding` maps an alias to a module. A `module-binding-declaration` declares a value in module scope. Under [SPEC-05](05-types-and-static-semantics.md#type-checking-and-inference-boundaries), check that the right side of `:=` manifestly exposes one complete type. Reject `:=` for module bindings, fields, parameters and results. Check write authority against [read visibility](04-names-modules-and-programs.md#visibility-limited-access-syntax). Mixed declaration and assignment targets use the multi-result statement rules.

### Nominal declarations and members

```text
struct-declaration = visibility? "struct" identifier generic-parameters? incorporation?
                     "{" (struct-member END)* "}"
struct-member      = field | states-block | "uncopyable" | "unconstructable"
                   | "nonconcurrent"
                   | method-declaration | operation-declaration | guarantee-declaration
field              = "<-"? member-modifiers typed-binding
states-block       = "states" "{" (state-axis END)+ "}"
state-axis         = identifier ":" state-choice ("|" state-choice)*
state-choice       = "="? identifier
interface-declaration = visibility? "compiler"? "interface" identifier generic-parameters?
                        "{" (interface-member END)* "}"
interface-member   = "uncopyable" | requirement | guarantee-declaration
requirement        = (method-signature | operation-signature) ("allows" "unsupported")?
protocol-declaration = "protocol" identifier generic-parameters?
                       "{" (requirement END)* "}"
variant-declaration = visibility? "variant" identifier "=" type-arm ("|" type-arm)+
enum-declaration   = visibility? "enum" identifier "{" (identifier END)+ "}"
error-declaration  = visibility? "error" identifier "{" ("description" "=" string-literal END)? "}"
```

In the struct header `<-` introduces conformance. Before a field it requests promotion. In a state axis `=` marks the default choice. Receiver shorthand belongs to method signatures. Interfaces admit requirements without storage. Only the toolchain may declare a `compiler interface` or a `protocol`. Protocol contracts determine which requirements may allow `unsupported`. Check variant alternatives for distinct concrete types. The only defined error metadata key is `description`.

### Resources, units, guarantees and tests

```text
resource-declaration  = visibility? "resource" identifier "{" (qualified-name END)* "}"
dimension-declaration = visibility? "unit_dimension" identifier "{" (dimension-item END)* "}"
dimension-item        = "base" "=" qualified-name | "derived" "=" dimension-expression
unit-declaration      = visibility? "unit" identifier ":" qualified-name "{" (unit-item END)* "}"
unit-item             = "symbol" "=" unit-symbol | operation-declaration | unit-conversion
guarantee-declaration = "guarantee" identifier "(" guarantee-target ("," guarantee-target)* ")"
                        ("by" "axiom")?
guarantee-target      = type operator-symbol type | qualified-name "(" type-list? ")"
test-declaration      = "test" (identifier | "module") block
```

Resource members name resources or nominal capabilities. A dimension specifies its base unit. A unit specifies its symbol and any conversion operations. [SPEC-09](09-generics-operations-and-units.md#guarantees-and-laws) restricts the guarantee kind, target shape and use of `by axiom`. Targets identify declarations by signature. A guarantee in an interface imposes an obligation. Proof blocks are deferred. Module-level `test name` associates a test with a callable or type and `test module` declares an integration test. Configuration files list test names in `tests`.

## Type forms

```text
qualified-name     = identifier ("::" identifier)?
type-list          = type ("," type)*
type               = type-arm ("|" type-arm)*
type-arm           = "?"? type-base dimensions? domain? unit-annotation? state-refinement?
                     incorporation?
type-base          = fundamental-type | named-type | error-type | "none" | callable-type
                   | composed-c-type
fundamental-type   = "bool" | "int" | "str" | "real" "<" expression ">"
                   | "byte" | "i8" | "i16" | "i32" | "i64"
                   | "u8" | "u16" | "u32" | "u64" | "f16" | "f32" | "f64"
named-type         = qualified-name type-arguments?
type-arguments     = "<" generic-argument ("," generic-argument)* ">"
generic-argument   = type | expression | allocator-mode
generic-parameters = "<" generic-parameter ("," generic-parameter)* ">"
generic-parameter  = identifier (incorporation | ":" type)?
incorporation      = "<-" named-type ("&" named-type)*
dimensions         = "[" dimension ("," dimension)* "]"
dimension          = expression domain?
error-type         = "error" ("<" qualified-name ("," qualified-name)* ">")?
state-refinement   = "s" "<" state-selection ("," state-selection)* ">"
state-selection    = identifier ":" identifier
```

Use the fundamental types available in the selected dialect, including `real<P>` in semantic source. Resolve a name in a generic argument against the corresponding parameter kind. A generic declaration introduces parameters. An application supplies arguments. Array dimensions describe the shape of the preceding type. In [callable patterns](09-generics-operations-and-units.md#generic-binding-syntax), `?` binds previously unknown symbols, including dimensions. Repeated symbols retain their established meaning. The optional constraint after a type pattern requires a generic binding context.

### Domains and quantities

```text
domain             = "d" (interval | "{" domain-expression "}")
domain-expression  = domain-intersection ("|" domain-intersection)*
domain-intersection = interval ("&" interval)*
interval           = "[" expression "]" | lower-bound "," upper-bound
lower-bound        = "[" expression | "(" (expression | "-" "inf")?
upper-bound        = expression "]" | (expression | "+"? "inf")? ")"
unit-symbol        = identifier | "s"
unit-annotation    = "u" "[" unit-expression "]" ("<" "diff" ">")?
unit-expression    = unit-factor (("*" | "/") unit-factor)*
unit-factor        = (identifier ".")? unit-symbol ("^" exponent)?
dimension-expression = dimension-factor (("*" | "/") dimension-factor)*
dimension-factor   = qualified-name ("^" exponent)?
exponent           = signed-number | "(" expression ")"
```

Only open interval ends can be unbounded. The sign in `d(-inf, 0)` and the omitted upper endpoint in `d[0,)` belong to the [domain grammar](05-types-and-static-semantics.md#domain-syntax-and-bounds). Within a composite domain, intersection (`&`) binds more tightly than union (`|`). In a sum type, `|` separates alternatives.

Unit symbols follow the [ASCII identifier rule](02-lexical-structure.md#source-encoding-and-identifiers) in declarations and uses. The reserved state marker `s` also spells the seconds symbol in this position. A quantity may use a plain symbol such as `u[degC]` or a qualified symbol such as `u[Length.m]`. The suffix `<diff>` applies to the quantity.

For units and dimensions, require an integer literal with an optional sign or a parenthesized expression with a compile-time-known integer value. Use the [numeric literal rules](02-lexical-structure.md#numeric-literal-forms) to check integer values. A following product or quotient at the same depth belongs to the unit or dimension expression. In `u[m^2/s]` the exponent ends at `2`. In `u[m^(N+1)/s]` it ends at the closing parenthesis. These restrictions do not apply to ordinary arithmetic powers.

### Declaration and type checks

- `struct List<E>` introduces the type parameter `E`. In `items: List<int>[8]`, the application supplies `int` for `E` and the dimension makes an array of eight lists. Reject `struct List[E]`. In a type position, `List[E]` can only describe an array and cannot supply a missing type argument.
- In `struct Matrix<T <- Numeric, M: int d(0,), N: int d(0,)>`, the first parameter requires conformance and the other two require positive integers. Given a conforming `Scalar`, `Matrix<Scalar, 2, 3>` makes a field declared as `data: T[M, N]` an array of shape `[2, 3]`.
- In a semantic declaration, `real<5>` supplies a positive compile-time precision. Reject bare `real` in concrete source even where explanatory examples use it as shorthand.
- In `matrix: ?T[M, N d[M,)]` inside a callable signature, bind the element type and two dimensions. The domain on `N` uses the prior dimension `M`. A result `T[N, M]` reuses both dimensions.
- In `reading: real<5> d(0,) u[K] | none | error<SensorFailure>`, the precision, domain and unit belong to the first arm. The error identity belongs to the third.
- In `file: File s<lifecycle: Open, access: Read>`, check both selections against the struct's state axes. A state selection cannot introduce a new axis.
- Reject a stored field inside an interface, a guarantee proof body and a resource declaration inside a local statement list.

Named closed sums use `variant`. Temporary multi-result signatures use comma-separated component types:

```text
MAPPING split(value: T) -> U, V
```

This syntax does not define a general tuple type. Multi-result transport is restricted to callable result signatures, `return` value lists or a directly forwarded multi-result invocation, and matching multi-binding or multi-assignment targets.

## Expressions

### Precedence and grouping

The following productions implement the [SPEC-06 operator table](06-expressions-and-execution.md#operators). Repeated binary operators at one level fold left. Exponentiation recurses through its right operand.

```text
expression         = disjunction result-allocator?
disjunction        = conjunction ("or" conjunction)*
conjunction        = negation ("and" negation)*
negation           = "not" negation | comparison
comparison         = conversion (comparison-op conversion)?
comparison-op      = "<" | "<=" | ">" | ">=" | "==" | "!="
conversion         = additive ("to" conversion-target)? | writable-conversion
conversion-target  = type | unit-annotation
additive           = product (("+" | "-") product)*
product            = signed-power (("*" | "/" | "//" | "%") signed-power)*
signed-power       = ("+" | "-") signed-power | power
power              = owned-operand ("^" signed-power)?
owned-operand      = ownership-action? postfix | propagation
propagation        = "try" (postfix ("to" conversion-target)? | writable-conversion)
ownership-action   = "move" | "copy" | "share"
```

In an explicit conversion, parse the target as a type or unit annotation. The [conversion rules](06-expressions-and-execution.md#type-conversions) determine whether a mapping exists. A bare domain such as `d(0,)` is not a target. A comparison admits only one comparison operator. The conditions `is` and `in` belong to control flow. Domain intersection and union remain inside the domain grammar.

When parsing `try`, consume the postfix operand and any immediately following `to` conversion before returning to arithmetic. This rule takes priority over the optional `to` in `conversion`. Parentheses can place an entire arithmetic expression inside the operand. Reject consecutive conversions at the same delimiter depth, including after `try`. To convert an intermediate result again, group the first conversion or bind its result separately.

### Postfix forms and operands

```text
postfix            = primary selector* ("?!" selector*)*
selector           = arguments | "." member-name | "[" expression-list "]"
member-name        = identifier | "release"
arguments          = "(" expression-list? ")"
expression-list    = expression ("," expression)*
primary            = literal | qualified-name | "this" | "(" expression ")"
                   | callable-literal | struct-literal | array-literal
                   | allocator-constructor
literal            = numeric-literal | string-literal | "true" | "false" | "none"
struct-literal     = named-type "{" (field-initializer END)* "}"
field-initializer  = identifier "=" expression
array-literal      = "[" expression (array-separator expression)* "]"
array-separator    = "," | ";" | "|"+
```

Apply suffixes from left to right. In `store.rows[i, j].read(key)?!`, select `rows`, index it with two coordinates, invoke the selected method and apply `?!` to its result. A selector after `?!` uses the successful value. Failure crashes before that selector runs. An ownership action applies to the selected operand, so `move record.payload` moves the field. Check whether each action is legal under [SPEC-08](08-ownership-lifetimes-and-state.md#ownership-access-and-rebindability-syntax). Scoped and postfix allocator selection use the [allocator forms](#ownership-and-allocator-forms).

Inside an [array literal](05-types-and-static-semantics.md#array-syntax), a comma separates elements, a semicolon separates rows and a run of adjacent bars separates higher dimensions. One bar marks dimension 3, two mark dimension 4 and each additional bar raises the dimension by one. These separators apply at the current literal depth. In `[f(a, b), c]` the first comma belongs to the invocation. In a struct literal, `=` separates a field name from its initializer.

### Expression checks

| Source | Required reading |
| --- | --- |
| `-2 ^ 2` | `-(2 ^ 2)`, yielding −4. The power is complete before the leading sign applies. |
| `a ^ b ^ c` | `a ^ (b ^ c)`. Operand evaluation still follows [source order](06-expressions-and-execution.md#evaluation-order-and-assignment-commit). |
| `a - b - c * d` | `(a - b) - (c * d)`. |
| `a + b to Target` | `(a + b) to Target`. |
| `try load() + 1` | `(try load()) + 1`. On error, propagate before evaluating the addition. |
| `try (total // count)` | Propagate a possible division error from the grouped quotient. |
| `value to A to B` or `try value to A to B` | Reject. In `(value to A) to B`, check each conversion independently. |
| `try value to Target` | `try (value to Target)`. Propagate a conversion error through a compatible declared result. To propagate an earlier call separately, bind its successful result first. |
| `not a < b and ready or done` | `((not (a < b)) and ready) or done`. Both binary Boolean operators short-circuit. |
| `a < b < c` | Reject chained comparison. |
| `call(x = y)` or `(x := true)` | Reject. Assignment and manifest declaration have no expression production. |
| `(x, y)` or `call((x, y))` | Reject. Parentheses group one expression. A result list has no tuple value. |

An argument or index list consumes its own commas. A return list or multi-result destination consumes commas under the statement grammar. A single argument cannot expand a multi-result invocation into several arguments.

Bridge text conversion uses regular `expression to TargetType` through registered `TextEncoding<E, S, D>` under [DEC-PROTOCOL-003](../design/decisions/registered-text-encoding-conversions.md). Encoding targets E and decoding targets str with encoded source E. E, S and D are ordinary generic type parameters; the state arguments of hook invocations are runtime values. Lookup/access uses ordinary function rules and registration lifetimes, with exactly one eligible registration required. The accepted hook names and typed contracts are owned by [SPEC-11](11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution). No extra selector, associated-type syntax or literal wildcard target is introduced.

Function calls and receiver-based method calls select distinct declaration forms. Neither form is an alternate spelling for the other; accepting a receiver-shaped first parameter does not make a function a method. [Chapter 5](05-types-and-static-semantics.md#migrated-src-arch-structs-001) owns this distinction.

## Statements and control flow

### Blocks and simple statements

```text
block               = "{" (statement END)* "}"
statement           = block | local-binding | assignment | multi-assignment
                    | invocation | return-statement | failure-statement
                    | if-statement | while-statement | for-statement | loop-transfer
                    | switch-statement | match-statement
                    | release-statement | registration | allocator-context | concurrency-statement
assignment          = (place | "_") "=" expression
place               = postfix
multi-assignment    = destination "," destination ("," destination)* "=" invocation result-allocator?
destination         = binding-modifiers typed-binding | place | "_"
invocation          = postfix
return-statement    = "return" expression-list?
failure-statement   = "crash" expression? | "assert" expression ("," expression)?
```

Use the [postfix grammar](#postfix-forms-and-operands) with two restrictions. A place must denote assignable storage. An invocation must end in a call, including a method call. Check the selected signature before accepting a standalone invocation. A member read such as `file.size` and an arithmetic expression such as `x + 1` cannot stand alone. The ownership, allocator and concurrency sections supply their own statement forms.

A bare `return` supplies zero components. `return none` supplies one. A comma in a return list separates component expressions. A single direct invocation can instead forward the entire result list. The [failure forms](07-callables-effects-and-errors.md#unrecoverable-failure-syntax) allow a crash with or without a diagnostic and an assertion with an optional message. The assertion condition must be Boolean. Use `try` and `?!` within expressions.

Assignment and manifest declaration are statement forms only. Neither `=` nor `:=` produces a value, may nest within an expression, or may form a chained assignment.

A standalone invocation statement is valid only when the selected callable declares no result. A callable declaring `-> none` returns an ordinary value and its invocation cannot stand alone.

The lone `_` is a discard target, not a binding. It may appear wherever one result or iteration binding is intentionally ignored, including `_ = invocation`, a component of a multi-result destination, and `for _ in iterable`. It may appear more than once in one destination list and cannot be read as an expression.

A multi-result destination may freely mix new typed bindings, existing assignable targets, and `_`. Its right-hand side must be one direct invocation returning the same number of result components. A `return` may either list the declared number of expressions or directly forward an invocation with an exactly matching multi-result signature.

### Multi-result checks

Assume `inspect(x)` returns `int, str, bool` and `label` is an existing assignable `str`.

```text
count: int, label, _ = inspect(x)
```

Resolve the destinations before calling `inspect` once. Commit the integer to the new binding, replace the string and discard the Boolean in that order. The new `count` becomes visible only after the whole statement commits. A failure during evaluation leaves the destinations unchanged. For indexed destinations, evaluate the places left to right before the call and reject potential overlap unless disjointness is proved. See [SPEC-06](06-expressions-and-execution.md#evaluation-order-and-assignment-commit).

```text
MAPPING relay(x: int) -> int, str, bool {
    return inspect(x)
}
```

Assume `inspect` is a compatible `MAPPING`. This return forwards all three components directly. Reject `count, label = inspect(x)` for the wrong arity, `consume(inspect(x))` for treating the results as an argument and `return (count, label, true)` for attempting to form a tuple. Reject `a = b = 1` because the second assignment cannot be an expression.

### Conditions and loops

```text
condition           = expression | refinement
refinement          = postfix "is" refinement-target | postfix "in" domain
refinement-target   = type-arm | signed-number | "initialized" | "uninitialized"
signed-number       = ("+" | "-")? numeric-literal
if-statement        = "if" condition block ("else" block)?
while-statement     = "while" condition block loop-exit
for-statement       = "for" iteration ("," iteration)* block loop-exit
iteration           = (identifier | "_") "in" ("d" interval | expression)
loop-exit           = ("completed" block)? ("broken" block)?
loop-transfer       = ("break" | "continue") identifier?
```

In a control header, the opening brace of the required body ends the header. For example, `if flag { ... }` tests the Boolean `flag`. [SPEC-06](06-expressions-and-execution.md#statements) distinguishes a Boolean test such as `x == 0` from the exact-value refinement `x is 0`. For `if value is initialized` and `if value is uninitialized`, test the [storage state](08-ownership-lifetimes-and-state.md#initialization-refinement-syntax) without reading the stored value. A live `none` is initialized. Reject an ordinary read on a path where initialization is unproven. Resolve other `is` targets against the subject's alternatives, enum members or numeric values. Reject `if flag is true`, `not shape is Circle`, `shape is Circle and ready` and `result = shape is Circle`. A refinement is a complete condition and cannot serve as a Boolean operand.

In `while x in d(0, 1]`, recheck membership on each iteration. In `for i in d[0, M), j in d[0, N)`, the commas inside the intervals separate bounds and the comma between them introduces the second iteration binding. Check iterability before entering the loop. A discarded binding in `for _ in items` introduces no name.

Normal exhaustion or a false loop condition selects `completed` when present. A break exiting the whole loop selects `broken` when present. In the two-binding example, `break j` ends the inner traversal for the current `i`, `continue i` advances the outer traversal and `break i` exits the whole construct. Resolve a named transfer to an enclosing iteration binding. Apply [scope cleanup](06-expressions-and-execution.md#completion-and-cleanup-order) on every exit.

### Value and type cases

```text
switch-statement    = "switch" expression "{" (value-case END)+ (fallback END)? "}"
value-case          = "case" (domain | expression) block
fallback            = "otherwise" block
match-statement     = "match" expression "{" (type-case END)+ (fallback END)? "}"
type-case           = "case" type-arm block
```

In `switch x`, `case d(-inf, 0)` selects a numeric domain and `case 0` selects a value. Resolve an enum case such as `case North` against the subject's enum. In `match shape`, `case Circle` selects a type alternative and refines the subject inside its block. A numeric interval cannot serve as a type case.

Both forms permit one optional final `otherwise` block. Apply the [coverage and disjointness checks](06-expressions-and-execution.md#case-coverage-and-disjointness) after resolving the subject and explicit cases. Reject either form if the compiler cannot prove that each possible input selects exactly one branch.

## Callable forms

### Signatures and implementations

```text
callable-kind        = "MAPPING" | "WITHIN" | "BEYOND" resource-bound?
resource-bound       = "<" qualified-name ("," qualified-name)* ">"
callable-declaration = visibility? (function-signature block | "compiler" function-signature)
method-declaration   = visibility? (method-signature method-body | "compiler" method-signature)
function-signature   = callable-kind identifier parameters results?
method-signature     = callable-kind method-name method-parameters method-results?
method-name          = member-name | "copy"
parameters           = "(" parameter-list? ")"
parameter-list       = parameter ("," parameter)*
parameter            = parameter-access typed-binding
parameter-access     = ownership? "mut"?
ownership            = "unique" | "shared"
method-parameters    = "(" receiver ("," parameter-list)? ")"
receiver             = parameter-access "this" ":" (type | receiver-state)
receiver-state       = "<" state-selection ("," state-selection)* ">"
results              = "->" result-component ("," result-component)*
result-component     = ownership? type
method-results       = results | "->" receiver-state
method-body          = block | "{" "unsupported" END "}"
callable-literal     = callable-kind parameters results? block
callable-type        = callable-signature | "(" callable-signature ")"
callable-signature   = callable-kind "(" parameter-types? ")" results?
single-result        = "->" result-component
parameter-types      = parameter-type ("," parameter-type)*
parameter-type       = parameter-access type
```

Only `BEYOND` takes a resource bound. For example, `BEYOND<network, clock>` limits the implementation's transitive external effects to those resources. Apply [SPEC-07](07-callables-effects-and-errors.md#resource-inference-and-declared-limits) to the implementation and the separate foreign trust rules to a foreign declaration.

Parameters without an ownership modifier grant temporary access, const by default and mutable with `mut`. A named function and a literal declare parameter names. A callable type retains the parameter contracts without names. A literal requires explicit types and cannot capture its surroundings.

In a method, the first parameter declares the receiver. For `open(mut this: <lifecycle: Closed>) -> <lifecycle: Open>`, the shorthand requires the closed state and establishes the open state on the same receiver. An ordinary typed receiver can instead use the enclosing type or the contract's `Self` where available. Invoke a method as `file.open()`. A separately declared function taking a file uses function syntax under [DEC-CALLABLE-001](../design/decisions/method-and-function-call-forms.md).

Permit the keyword `copy` as a method name only for the [CopyableBridge hook](11-representation-dialect-and-bridge.md#bridge-lifecycle-interface-signatures). Permit `release` as a method name or selection only for the [MemoryProvider and ForeignMemoryProvider contracts](11-representation-dialect-and-bridge.md#raw-byte-access-and-providers) and their implementations. Neither introduces a general identifier. `copy value` and `release value` keep their ordinary meanings.

### Nested callable types

When parsing a parameter, a comma at the enclosing parameter list's delimiter depth always separates parameters. For an ungrouped callable type at that depth, use `single-result?` in place of `results?` in `callable-signature`. To supply a callable returning multiple components as one parameter, enclose its entire signature in parentheses. Inside those parentheses the full `results` production applies. Commas within the inner parameter list or a nested type argument list stay inside their own delimiters.

| Callable type | Outer parameters | Inner results |
| --- | --- | --- |
| `MAPPING(MAPPING(int) -> int, bool)` | A callable and a Boolean | One integer |
| `MAPPING((MAPPING(int) -> int, bool))` | One callable | An integer and a Boolean |
| `MAPPING(MAPPING(int, int) -> error<A, B>, bool)` | A callable and a Boolean | One error value from the declared domain |

The same boundary applies to named parameters. In `MAPPING apply(f: MAPPING(int) -> int, x: int) -> int`, the comma introduces `x`. Grouping encloses a callable signature only. Reject `MAPPING((int, bool))` because `(int, bool)` is not a type. An outer signature such as `MAPPING(int) -> int, bool` still declares two results.

In a result list, each comma continues the most recent ungrouped result arrow at that depth. Apply this recursively. Closing a grouped callable restores the enclosing result list. The parameter-list rule above takes precedence at parameter-list depth.

| Declaration signature | Results of the declared function | Results of the returned callable |
| --- | --- | --- |
| `MAPPING factory() -> MAPPING(int) -> int, bool` | One callable | An integer and a Boolean |
| `MAPPING factory() -> (MAPPING(int) -> int), bool` | A callable and a Boolean | One integer |
| `MAPPING factory() -> int, MAPPING(int) -> bool, int` | An integer and a callable | A Boolean and an integer |

For the first signature, reject `return handler, true` even if `handler` returns an integer. The second signature accepts that return when `handler` has the declared callable type. Parentheses group the signature without creating a tuple.

### Operations and body ownership

```text
operation-declaration = visibility? (operation-signature method-body
                        | "compiler" operation-signature)
operation-signature   = "OPERATION" operation-name (parameters | method-parameters) results
operation-name        = identifier | operator-symbol
unit-conversion       = operation-signature "=" expression
```

Resolve `operator-symbol` against the existing unary and binary operator inventory and check the operand signature. A named operation such as `normalize` and a symbolic operation such as `+` both follow [SPEC-09](09-generics-operations-and-units.md#declared-operations). Neither introduces a fourth callable kind. Within a unit declaration, the [conversion examples](09-generics-operations-and-units.md#unit-relationships-and-conversion) also use a single expression after `=`.

| Declaration context | Body rule |
| --- | --- |
| Ordinary function, literal or implemented method | A source body is required. Only a method satisfying a requirement marked `allows unsupported` may use a body containing solely `unsupported`. |
| Interface or protocol requirement | Write the signature without a body. For example, `MAPPING area(this: Self) -> int` in an interface requires an implementation. |
| `compiler interface` | Compiler ownership applies to the contract. Its required methods remain signatures and a program implementation supplies inspectable bodies. |
| `protocol` | Already compiler-owned. Reject `compiler protocol`. |
| `compiler MAPPING`, `compiler WITHIN`, `compiler BEYOND` or `compiler OPERATION` | Only the toolchain may supply the bodyless implementation. Reject an attached source body or an attempt by program code to declare an intrinsic. |

For example, the compiler supplies `compiler MAPPING makeMemoryRequest(extent: u64, alignment: u64) -> MemoryRequest | error<BadConversion>`. The numeric operations `floor`, `ceil`, `truncate` and `round` use `compiler OPERATION`. The modifier leaves invocation, effect and result checking unchanged under [DEC-COMPILER-001](../design/decisions/compiler-owned-bodyless-callables.md). Signature-only semantic bridge declarations follow the separate [bridge rules](#representation-and-bridge-forms).

### Entry declarations

```text
entry-declaration = "entry" entry-environment? callable-kind identifier "(" ")"
                    results? root-allocator? block
entry-environment = "<" parameter-list ">"
```

An entry replaces ordinary visibility at semantic module scope. Host values appear in its environment, leaving the ordinary parameter list empty. Only an entry can select a root allocator at the declaration under [SPEC-08](08-ownership-lifetimes-and-state.md). Ordinary callables inherit the current allocator.

### Callable checks

The first declaration names a function. The second uses a callable type on the left and a literal on the right.

```text
MAPPING twice(x: int) -> int { return x * 2 }
double: MAPPING(int) -> int = MAPPING(x: int) -> int { return x * 2 }
```

In a callable body, `notify()` may stand alone if the selected signature is `WITHIN notify()`. If the declaration instead reads `WITHIN notify() -> none { return none }`, it returns one value. Use `_ = notify()` to discard it. A result clause `-> int, bool` declares two components and requires two matching destinations when consumed locally. A clause `-> int | none` declares one sum result.

## Ownership and allocator forms

### Binding and transfer contexts

Use [binding modifiers](#declarations-and-bindings) on stored values and [parameter access](#signatures-and-implementations) on parameters and receivers. Apply the [ownership actions](#precedence-and-grouping) in expression position and `release` in statement position.

| Form | Interpretation |
| --- | --- |
| `shared mut final cache: Cache` | Shared ownership, mutable access and a binding that cannot be rebound. |
| `mut item: Item` in a parameter list | Temporary mutable access. |
| `unique mut item: Item` in a parameter list | Transfer unique ownership with mutable access. The caller can supply `move source`. |
| `copy source` or `share source` | Request an independent copy or shared ownership under [SPEC-08](08-ownership-lifetimes-and-state.md#ownership-access-and-rebindability-syntax). |
| `release source` | End the binding's live relationship. Reject use as a value, including `x = release source`. |

### Registration and allocator sources

```text
release-statement     = "release" expression
registration          = "register" identifier ":" named-type "=" expression allocator-fallback?
allocator-fallback    = "fallback" "[" qualified-name ("," qualified-name)* "]"
allocator-protocol    = "Allocator" "<" allocator-mode ">"
allocator-mode        = "fallible" | "infallible"
allocator-constructor = qualified-name "<" allocator-mode ">" arguments
allocator-source      = qualified-name | allocator-constructor | qualified-name arguments
allocator-context     = "@" allocator-source block
root-allocator        = "@" allocator-source
task-allocator        = "@" allocator-source
result-allocator      = "@" qualified-name
```

In a [registration](05-types-and-static-semantics.md#compiler-owned-protocols), resolve the declared type to a compiler-owned protocol and check the initializer for conformance. The registry owns and pins the instance. For a concrete allocator registration, match the protocol application against `allocator-protocol`. Reject `register scratch: Arena<infallible> = Arena()` because the annotation names an implementation. The initializer can use ordinary invocation with a contextually determined mode or supply it explicitly. An explicit allocator constructor in a registration is subject to ordinary error handling.

Only an allocator registration accepts `fallback`. Each list item must statically resolve to an allocator registration. Check cycles, lifetimes and concurrency compatibility. After an allocation failure, try the listed registrations in order. The original mode governs final failure. Deallocate through the allocator recorded in the successful allocation’s provenance without searching the list again. The list supplies static metadata and cannot be replaced by an array expression.

Use `nonconcurrent` only in an allocator or memory-provider implementation under [SPEC-08](08-ownership-lifetimes-and-state.md#allocator-context-syntax). Check the five required allocator methods against the compiler-owned protocol. Only `resize` and `reallocate` permit an `unsupported` body.

The two reserved mode words are valid generic arguments only in allocator mode positions. In `Allocator<fallible>`, the argument is a mode. Reject `List<fallible>` for a list expecting an element type. An allocator implementation may forward its single-letter mode parameter as in `struct Arena<M> <- Allocator<M>`.

### Allocator scope checks

Assume `reserve` and `system` are compatible longer-lived registrations. For this example the arena constructors succeed without a recoverable error.

```text
register scratch: Allocator<fallible> = Arena() fallback [reserve, system]
@scratch {
    work()
}
@Arena<infallible>() {
    work()
}
```

1. The first block selects the existing `scratch` registration. Leaving that block restores the previous context. The registration remains live until its declaration scope ends. Reject `release scratch`. Local deregistration follows cleanup of dependent values and completion of joined tasks.
2. The second block constructs an anonymous registration. Backing storage dependent on it cannot escape. Clean dependent values before deregistration at block exit.
3. If construction can fail, a local registration can use `try Arena<infallible>()` in a compatible callable. The mode describes subsequent allocations. A top-level registration is permanent and a constructor error crashes package initialization before entry.

At an execution root, `entry BEYOND main() @Arena<infallible>() { ... }` constructs the root allocator. An entry may also select an allocator supplied through its environment. Ordinary function and method declarations have no `root-allocator` position. They inherit the current allocator and may establish contexts in their bodies.

### Expression result placement

The optional `result-allocator` follows a complete expression, outside all arithmetic, conversion and Boolean operators. It selects the allocator for every intermediate and final result produced within that expression. Nested expressions inherit the selection unless they have their own suffix. Parentheses delimit a narrower selection. An argument or a return component is also an expression with its own boundary. A suffix on a direct multi-result invocation covers all its results and preserves direct transport.

| Expression | Result of `build()` | Result of addition |
| --- | --- | --- |
| `a + build() @persistent` | `persistent` | `persistent` |
| `a + (build() @persistent)` | `persistent` | Current allocator |
| `a + (build() @scratch) @persistent` | `scratch` | `persistent` |

These placements apply where results require storage. See [SPEC-08](08-ownership-lifetimes-and-state.md#allocator-contexts) for lifetime, failure and internal allocation rules. In `x = move x @persistent`, the result selection covers the move and relocation requires unique authority.

In `task work() @scratch`, the task declaration consumes `task-allocator` after the direct invocation. It selects the task's allocator for the task lifetime. An inline task constructor creates a task-scoped registration. Without the suffix the task inherits the current allocator. See [SPEC-10](10-concurrency.md).

## Concurrency forms

### Concurrent scopes and task declarations

```text
concurrency-statement = concurrent-scope | lock-statement
concurrent-scope      = "concurrent" "{" (task-declaration END)* "}"
task-declaration      = "task" task-domain? task-destinations? invocation task-allocator?
task-domain           = "(" (iteration | expression) ")"
task-destinations     = destination ("," destination)* "="
lock-statement        = "lock" lock-target block
lock-target           = qualified-name ("." identifier)* | "this" ("." identifier)+
```

Only task declarations occur directly inside a `concurrent` scope. Each task invokes a callable. Reuse the [direct invocation and destination rules](#blocks-and-simple-statements) and check the full result signature, including error alternatives. An invocation without destinations must declare no result. A task body such as `task { work() }` is invalid. A callable invoked by a task can contain its own concurrent scope.

The optional [task allocator](#registration-and-allocator-sources) follows the invocation and selects the task's allocator. Without it, the task inherits the current allocator. An expression suffix inside an argument stays within that argument. Check registration lifetime and overlapping use under [SPEC-10](10-concurrency.md#tasks).

```text
concurrent {
    task loaded: Config | error<Load> = loadConfig(path)
}
config: Config = try loaded
```

Here the task has one typed destination and one direct call. `loaded` becomes usable after the join. Reject `task loaded: Config = try loadConfig(path)` because propagation would wrap the task invocation. A trailing `?!` on that invocation also fails the direct-call requirement. The invoked callable can use ordinary error handling inside its own body.

### Task domains and indexed results

```text
results: T[N]
concurrent {
    task(i in d[0, N)) results[i] = f(i)
}
```

The first closing parenthesis ends the half-open interval. The second ends the task domain. For each index, `results[i]` is an existing destination and `f(i)` is the invocation. With `N = 3`, the calls supply indices 0, 1 and 2. Establish full array initialization after a successful join when each element receives its result exactly once. Reject `results[0]` as the common target of these three tasks because the writes overlap.

The counted form `task(N) process()` uses the expression alternative and makes the same number of calls as an unused index over `d[0, N)`. It introduces no visible index. A task domain must be finite and iterable. Its size may be known at runtime. Reject `task i in d[0, N) f(i)` without the required parentheses.

Under [task result publication](10-concurrency.md#task-results), results remain pending until all tasks join. With no crash, commit in declaration order and then domain iteration order within each declaration. Recoverable errors commit as values. A crash prevents all commits, including writes to existing destinations. Siblings still finish and pending results clean up in reverse order.

### Synchronization regions

`lock` takes one named `shared mut` binding or member and an ordinary statement block. For example, `lock this.cache { update(this.cache) }` permits a sequential call. Reject `lock items[i]`, `lock lookup()` and multiple targets in one acquisition. A lock directly inside a task list is invalid.

In `lock x { lock y { work() } }`, distinct targets establish the order `x` before `y`. A potentially concurrent reverse order is a compile error. Reacquiring a provably identical lock in the same logical task leaves the outer acquisition intact. Child tasks inherit no locks. Apply [SPEC-10 synchronization checks](10-concurrency.md#synchronization-regions), including cleanup before unlock and rejection of parent-lock/child-join cycles.

## Representation and bridge forms

### Dialect roots and ordered layout

The [source roots](#compilation-units-and-file-roots) select these alternatives in addition to shared declarations. Only the semantic root admits `bridge-contract`. Only the representation root admits `representation-declaration`.

```text
representation-declaration = ordered-struct | foreign-block | bridge-implementation
ordered-struct     = visibility? "ordered" "<" expression ">" "struct" identifier
                     generic-parameters? incorporation? "{" (ordered-member END)* "}"
ordered-member     = struct-member | padding
padding            = "_" ":" "byte" "[" expression "]"
```

In `ordered<4> struct Header`, the first angle pair supplies the aggregate alignment. Any generic parameters follow the struct name. Validate fixed extents, supported alignment and size divisibility under [SPEC-11](11-representation-dialect-and-bridge.md#ordered-layout-and-packed-access). Only an ordered member list admits `_: byte[1]`. It creates no named field or discard destination.

Parse `header.byteSize()`, `header.byteAlignment()` and `header.byteOffset("code")` as ordinary member calls. Check the receiver, direct representation and compile-time field name under [layout inspection](11-representation-dialect-and-bridge.md#stored-field-offsets). A string operand here does not grant ordinary representation code the semantic type `str`. The [request factory and metadata queries](11-representation-dialect-and-bridge.md#memory-request-and-region-metadata-cases) likewise use ordinary calls.

### Bridge contracts and implementations

```text
bridge-contract     = visibility? "bridge" (function-signature | opaque-struct)
opaque-struct       = "struct" identifier generic-parameters? "{" (exposed-method END)* "}"
exposed-method      = visibility? "bridge" method-signature
bridge-implementation = "implements" "bridge" (bridge-function | bridge-struct)
bridge-function     = callable-kind qualified-name parameters results? block
bridge-struct       = "struct" qualified-name generic-parameters? incorporation
                      "{" (bridge-member END)* "}"
bridge-member       = struct-member | "implements" "bridge" method-signature block
```

The semantic contract has no implementation body. Its opaque struct contains only exposed method signatures. A top-level implementation names the contract using ordinary lookup. A nested method uses its local name because the enclosing implementation already identifies its owner. Apply [signature matching](11-representation-dialect-and-bridge.md#matching-bridge-declarations-to-implementations) after resolution. Preserve each parameter and generic binding name, compare resolved type identities and require exactly one implementation per included contract in the package closure.

An implementing struct must conform to exactly one of `Bridge` and `CopyableBridge`, counting inherited conformance. Its ordinary methods supply the [lifecycle hooks](11-representation-dialect-and-bridge.md#bridge-lifecycle-interface-signatures). Reject a missing hook, explicit hook invocation or extraction, and any attempt to grant compiler ownership to a program implementation. A free bridge function has no lifecycle interface requirement.

The implementation uses an ordinary [block](#blocks-and-simple-statements). [Bridge-local privileges](11-representation-dialect-and-bridge.md#bridge-local-semantic-parameters-and-component-bindings) permit the repeated semantic signature, access to its inputs and construction of its declared result. They do not permit forwarding semantic-only values to native helpers, even through aliases. Apply the ordinary effect, error, ownership and cleanup checks to every path.

### Foreign blocks and carrier syntax

```text
foreign-block       = "foreign" "C" "{" (foreign-item END)* "}"
foreign-item        = "include" string-literal | foreign-adapter | foreign-backing
foreign-adapter     = visibility? "BEYOND" resource-bound? identifier parameters results? block
foreign-backing     = struct-declaration | "implements" "bridge" bridge-struct
composed-c-type     = "C" "::" "(" C_TYPE_NAME ")"
writable-conversion = "mut" place "to" conversion-target
```

The foreign forms require the originating lexical environment. Resolve `C::name` through the ordinary qualified-name shape against the header environment in value or type position. For `C::(type-name)`, consume one complete target-profile C type-name, respecting nested declarator parentheses. The outer closing parenthesis belongs to Skiss. For example, `C::(_Bool (*)(int))` is one conversion target. Reject C expression syntax in this position.

Use the existing struct productions for private resource, handle and provider implementations tied to this environment. Check `foreign-backing` against [private backing restrictions](11-representation-dialect-and-bridge.md#private-resource-backing). Declaring an ordinary struct here cannot grant it carrier storage. A direct adapter must declare `BEYOND`. Nested methods and callback literals retain their own signature and effect rules.

Use `writable-conversion` only for writable foreign pointer access, as in `mut buffer to C::(unsigned char*)`. Require a mutable place and the [direct write proofs](11-representation-dialect-and-bridge.md#passing-skiss-storage-to-c). This prefix does not modify ordinary call arguments. Header calls, carrier projections, assignments and callback conversions reuse the ordinary expression and statement forms with the following restrictions.

Representation source may contain repeatable module-level `foreign C { ... }` blocks. Each block selects the compiler-owned C ABI profile but creates no ordinary Skiss namespace; its declarations enter the enclosing ordinary module namespace. The profile identifier after `foreign` is also the block-local foreign qualifier. `C::name` refers to a named header entity or simple named C type, while `C::(type-name)` delimits a composed C type-name. The parenthesized region accepts the selected profile's complete C type-name grammar, including supported qualifiers, pointers, arrays, function pointers, aggregate or enum specifiers, and target convention or type attributes. Named entities used there must come from an included header. It accepts no C expression, declaration, statement, initializer, or macro invocation. A future profile `X` therefore uses `X::name` and `X::(...)` without another outer syntax.

A `foreign C` block may appear only in representation source and may contain repeatable `include "header.h"` declarations. Each include makes the header's typed C entities and compiler-evaluable object-like constant macros available throughout that block-local foreign environment without a separate `import` form. Included headers are the sole source of C declarations; Skiss source has no production for manually declaring a C function, object, typedef, struct, union, enum, or other C entity. An object-like macro is available only when its fully preprocessed replacement is one C constant expression accepted by the selected C frontend; its result remains a sealed C value. Function-like macros and arbitrary macro expansion cannot appear in Skiss adapter source; macros may still participate internally in preprocessing the header. A foreign callable's exported name has no automatic relationship to an included C name; an explicit adapter-body reference selects the C entity used. The callable's exported signature uses only shared and representation-dialect types available in `.rskiss`; the block does not grant access to semantic-only types, and callers cannot name or extract its C carriers. [Private resource backing](11-representation-dialect-and-bridge.md#private-resource-backing) exposes only the enclosing Skiss contract. A header-declared object is a sealed block-local storage place: reading yields its carrier and assignment requires a non-`const` declaration plus a compatible carrier. Address access uses `C::object to C::(const T*)` or `mut C::object to C::(T*)`, not C `&` syntax. `volatile`, atomic, and thread-local objects have no initial access production. Foreign output storage uses ordinary declaration-site `mut` and initialization state with ordinary call syntax; there is no `out` keyword or argument form.

Header preprocessing configuration is not Skiss grammar. `include` resolution checks the containing `.rskiss` directory, configured include roots in declared order, and target-system roots. The project/build environment supplies include roots and user preprocessing configuration; the selected C profile supplies target predefined macros. The toolchain tracks direct and transitive headers and effective preprocessing inputs as compilation dependencies. Exact external configuration spelling remains toolchain-defined.

Foreign-boundary conversions are compiler-understood `to` conversions within that lexical environment. Every conversion between a sealed C carrier and a Skiss representation value requires an explicit `to`; contextual typing never treats them as the same type, even when an exact mapping lowers to no machine operation. A defined value-dependent mapping failure produces the ordinary compiler-owned error `BadConversion` and may be propagated with `try`; an exact mapping excludes it, and the compiler does not guess an undefined conversion. `try value to ForeignType` groups as `try (value to ForeignType)`.

A sealed C value is opaque. Besides block-local storage, authorized private backing, compatible C calls or storage, and explicit `to`, its only direct forms are aggregate member and fixed-array element projections. A projection remains a sealed carrier/place and may only feed a C call, `to`, or permitted initialization/assignment. Fixed-array indexing is extent-checked. No C carrier is an operand of arithmetic, comparison, Boolean, bitwise, cast, or other ordinary value computation, and C pointers have no dereference or indexing form. Operations on foreign-owned pointees use compatible C calls. Explicit `to` establishes a Skiss value, absence or a resource under its own contract.

No aggregate or array conversion is inferred from matching names, fields, shape, or layout. Member and fixed-array element translation is written projection-by-projection with explicit `to`; selecting a union member is an explicit trusted foreign-contract assertion.

`source to C::(const T*)` establishes read-only C pointee access over the converted source extent and may create temporary storage through its last adapter use. Calls do not retain that pointer by default. Longer retention adds no syntax: every successful adapter path must transfer unique backing storage or a representation-owned copy into the returned concrete `ForeignMemoryHandle`; retained shared borrowing is invalid. Direct `mut source to C::(T*)` is valid only with proven exact element representation, alignment, extent, and mutable authority. Otherwise writable interoperation uses C-local storage followed by explicit output translation; no hidden copy-back form exists.

Inbound pointer conversion is target-led for Skiss values with their complete target contracts, ordinary absence, and nominal resources. For [copied arrays](11-representation-dialect-and-bridge.md#inbound-array-and-text-cases), `pointer to Target` uses the target dimensions, including counts obtained through header calls. No additional operand is needed for these cases. Direct conversion to `MemoryRegion` is not a production. Privileged construction within foreign adoption uses ordinary invocation of the bodyless compiler-provided `makeMemoryRegion(pointer, byteLength)` function, returning `MemoryRegion | error<BadConversion>`. Its byte-length parameter is u64; the function uses `compiler BEYOND` and the C data-pointer eligibility rules in SPEC-11, with compiler binding following the established ownership and cleanup contracts. It does not establish general positional type construction. Transferred foreign ownership uses `ForeignMemoryProvider<H>.adopt`, where `H` implements the non-generic `ForeignMemoryHandle` interface and itself serves as provider-specific storage authority. The handle interface uses ordinary method syntax for extent, alignment, initialized-prefix evidence, and consuming cleanup; no `Storage` parameter or special evidence-block production exists. `adopt` has the fixed result `MemoryRegion | error<BadConversion>`.

Foreign adapters add no error syntax. `error<...>` remains a type form, and `return ErrorIdentity` returns a registered ordinary error value under SPEC-07.

Foreign callables retain the ordinary callable signature rule: `-> Result` declares a result, no `->` declares no result, and `-> none` returns the ordinary `none` value. Foreign mapping uses `to`, not `->`.

A block-local call may invoke a header-declared C variadic function, but this adds no variadic Skiss declaration or argument-spread production. Every generated C call contains a statically known, explicitly written argument list. Each variadic argument requires explicit conversion to its post-promotion C carrier. Multiple fixed-signature wrappers, explicitly indexed fixed-array elements, or ordinary branches selecting separately written fixed-arity calls require no additional grammar.

The direct foreign adapter production excludes `MAPPING` and `WITHIN`. A future trusted narrower form is not part of the current grammar.

The initial C callback facility is limited to callbacks whose authority and generated function pointer remain within one receiving C call. They may be invoked synchronously only on the same execution thread that entered C, and every invocation must finish before that call returns. No retained, asynchronous, or foreign-thread callback form is part of the grammar. An adapter-local noncapturing callable uses sealed C carriers in its parameter and result declarations, then converts at the receiving C call site with the complete function-pointer type: `callback to C::(function-pointer-type)`. The C parameter never causes implicit contextual conversion. `callback to C` is invalid, and no callback-specific declaration keyword exists. A callable whose result admits a recoverable error cannot be converted to a C function pointer; failures must be handled inside the callback and explicitly translated into a C-compatible result. `crash` terminates execution at the ABI boundary without returning into or unwinding through C.

A sealed C function-pointer carrier becomes invocable only through explicit conversion to an adapter-local callable type: `try raw to BEYOND(C::(T)) -> C::(R)`. Its parameter and result carriers must be compatible with the header-derived function-pointer type and convention. Null produces `BadConversion` unless excluded by established evidence. The resulting callable cannot escape the foreign environment or outlive source-pointer authority. Direct `raw(...)`, `*raw`, and implicit conversion have no production.

These accepted forms close the initial adapter-body grammar. C casts, `sizeof`, `_Alignof`, `offsetof`, address-of, dereference, pointer arithmetic, compound literals, C initializers, and other C expression forms have no production. Non-bit-field aggregate members and fixed-array elements are the only direct storage projections. C bit-fields require typed helper functions; flexible-array tails require explicit bounded pointer or region access; incomplete aggregates cannot be materialized or projected. Header-defined typed helpers and compiled C shims may expose such operations through ordinary accepted calls.

Both bare `BEYOND` and refined `BEYOND<resource, ...>` forms are valid for a foreign callable. Bare `BEYOND` has the universal conservative external effect; the angle-bracketed form supplies an ordinary trusted resource bound.

### Dialect checks

Assume the package includes both modules below and exposes the semantic module as `api`. In `api.skiss`, declare a shared-value function and an opaque type.

```text
module api
public bridge MAPPING negate(value: bool) -> bool
public bridge struct Flag {
    public bridge MAPPING isSet(this: Flag) -> bool
}
```

In `backend.rskiss`, use the API directly. Assume the included header declares `_Bool invert(_Bool)`.

```text
module backend
use api

implements bridge MAPPING api::negate(value: bool) -> bool {
    return not value
}

implements bridge struct api::Flag <- Bridge {
    private enabled: bool
    BEYOND cleanup(mut this: api::Flag) {}
    implements bridge MAPPING isSet(this: api::Flag) -> bool {
        return this.enabled
    }
}

foreign C {
    include "flags.h"
    BEYOND invertFlag(value: bool) -> bool {
        raw: C::(_Bool) = C::invert(value to C::(_Bool))
        return raw to bool
    }
}
```

1. The ordinary `return` in `negate` uses Boolean negation. Replacing it with a call to `invertFlag` violates the `MAPPING` effect contract. Renaming only the implementation parameter fails pairing.
2. Both receiver spellings resolve to the same `Flag`. Its semantic declaration cannot contain `enabled` or a body. The implementation reads the private field through `this` and supplies cleanup independently of the exposed method. Reject a qualified nested method name.
3. The adapter converts both Boolean values explicitly. Reject `return raw`, a carrier in the exported signature and a semantic-only `int` binding in the adapter. Moving the foreign block into the semantic file fails at the file root.
4. Parse `try makeMemoryRegion(pointer, byteLength)` as propagation over an invocation. Reject it in `invertFlag` even with eligible arguments. Only [authorized adoption](11-representation-dialect-and-bridge.md#region-construction-during-foreign-adoption) binds it to the consumed handle and registered provider.
5. In the [Vector3 example](11-representation-dialect-and-bridge.md#shared-values-and-aggregate-components), the native call consumes explicitly converted components. Its three results initialize three bindings. Ordinary field initializers construct the semantic result under the bridge privilege. Reject the same semantic construction in an ordinary native helper.

## Diagnostics and ambiguity

Use the [longest punctuation match](02-lexical-structure.md#punctuation) before parsing. Reject `if x<-1 {}` because `<-` cannot serve as a comparison. Reject `items: List<int>=other` because `>=` cannot close a type argument list. Accept the syntax of `if x < -1 {}`, `items: List<int> = other` and `items: List<List<int>> = other`. A valid tokenization receives no additional diagnostic merely because a shorter token could have matched.

Reject a missing or unexpected token, an incomplete item at a boundary or a declaration outside its file root. Apply the contextual rules for `single-result` in [parameter lists](#nested-callable-types) and `allocator-protocol` in [registrations](#registration-and-allocator-sources). The `operator-symbol` inventory comes from [declared operations](09-generics-operations-and-units.md#declared-operations). A successful parse still requires static checks, including assignable destinations, result arity, effect bounds and dialect access. Exact recovery and diagnostic wording are implementation-defined.

After `in`, parse `d[1, 4]` as a closed iteration interval and `[1, 4]` as an array expression. Reject `[0, N)` without `d` in either a loop or an indexed task. Grouping an array expression leaves it an array.

## Migration state

All syntax-v2 sections are reconciled in their owning feature chapters and indexed here as recorded by the [source map](appendices/source-map.md).
