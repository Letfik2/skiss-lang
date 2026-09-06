# Open Items

This is the canonical registry for unresolved, deferred, excluded, and resolved specification work. Entries expose missing rules without deciding them. Implementation blockers reference these IDs rather than restating their content.

## Entry contract

```text
ID: OPEN-<TOPIC>-NNN
Title:
Status: Open | Deferred | Excluded from first implementation | Resolved
Applies to:
Affected chapters:
Owner: person/role or Unassigned
Why unresolved:
What it blocks:
Source references:
Resolution or decision link:
```

No item is marked “Excluded from first implementation” until that implementation's scope is decided.

<a id="migrated-src-arch-deferred-001"></a>
All deferred areas named by current authoritative sources are represented below as canonical open or deferred items.

## Scope

### OPEN-SCOPE-001 — First-compiler feature baseline

- **Status:** Open
- **Applies to:** Toolchain
- **Affected chapters:** All
- **Owner:** Unassigned
- **Why unresolved:** Sources target one compiler but do not select which incomplete or deferred features that compiler must initially support.
- **What it blocks:** Final blocker severity, initial conformance boundary, and use of “Excluded from first implementation.”
- **Source references:** [Migration guide §1](../../migration_guide.md#1-purpose), [§7 Phase 5](../../migration_guide.md#phase-5--close-implementation-blockers)
- **Resolution or decision link:** None

## Lexical structure and grammar

### OPEN-LEX-001 — Numeric-literal grammar

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Accepted forms, bases, separators, exponents, signs, and malformed-literal boundaries are not defined.
- **What it blocks:** Complete lexer and parser behavior for numeric literals.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments), [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** None

### OPEN-LEX-002 — String escaping and literal grammar

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Delimiters, escapes, invalid sequences, multiline forms, and source-to-`str` decoding are unspecified.
- **What it blocks:** Complete lexer and parser behavior for string literals.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments), [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** None

### OPEN-LEX-003 — Statement and newline termination

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Sources do not define when whitespace or line endings terminate or continue syntax.
- **What it blocks:** Deterministic tokenization and parsing across line boundaries.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments), [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** None

### OPEN-LEX-004 — Nested block comments

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-02
- **Owner:** Unassigned
- **Why unresolved:** `/* ... */` exists, but nesting behavior is undecided.
- **What it blocks:** Complete block-comment lexing and diagnostics.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments)
- **Resolution or decision link:** None

### OPEN-LEX-005 — Source encoding and Unicode policy

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-02
- **Owner:** Unassigned
- **Why unresolved:** Encoding, normalization, permitted identifier characters, and invalid-code-unit handling are absent.
- **What it blocks:** Portable source decoding, identifier comparison, and lexical diagnostics.
- **Source references:** [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** None

### OPEN-DIALECT-001 — Dialect file selection

- **Status:** Open
- **Applies to:** Toolchain, Semantic dialect, Representation dialect
- **Affected chapters:** SPEC-02, SPEC-03, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** The sources require distinguishable dialect files but do not define file extensions, selection precedence, or diagnostics for mismatches.
- **What it blocks:** Deterministic source classification and dialect-specific parsing.
- **Source references:** [architecture v5: Low-Level / Representation Layer](../../archive/foundational_architecture_v5.md#low-level--representation-layer), [migration guide §6.11](../../migration_guide.md#611-representation-dialect-and-bridge)
- **Resolution or decision link:** None

### OPEN-PARSER-001 — Complete concrete grammar

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Current sources use examples and prose templates rather than one complete grammar.
- **What it blocks:** Parser completeness and syntax-derived conformance tests.
- **Source references:** [migration guide §6.3](../../migration_guide.md#63-syntactic-grammar)
- **Resolution or decision link:** None

### OPEN-PARSER-002 — Parsing ambiguities

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Interactions among declarations, expressions, type forms, temporary tuples, refinements, generics, and allocator syntax have not been checked as one grammar.
- **What it blocks:** Marking syntactic grammar Implementable.
- **Source references:** [migration guide §6.3](../../migration_guide.md#63-syntactic-grammar)
- **Resolution or decision link:** None

## Names, modules, and programs

### OPEN-NAME-001 — Declaration order and forward references

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Syntax permits a unit dimension to reference a following unit, but broader declaration-order rules are not formalized.
- **What it blocks:** Deterministic name binding and cycle diagnostics.
- **Source references:** [syntax v2: Units](../../archive/syntax_v2.md#units-and-unit-conversions)
- **Resolution or decision link:** None

### OPEN-MODULE-001 — Name lookup and `use` resolution

- **Status:** Open
- **Applies to:** Common, Toolchain
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Module declarations and project aliases exist, but exact namespace mechanics, lookup order, ambiguity rules, and transitive resolution are incomplete.
- **What it blocks:** Implementable module and program semantics.
- **Source references:** [syntax v2: Projects, Packages, and Modules](../../archive/syntax_v2.md#projects-packages-and-modules), [architecture v5: Modules and implementation groups](../../archive/foundational_architecture_v5.md#modules-and-implementation-groups)
- **Resolution or decision link:** None

### OPEN-MODULE-002 — Linkage, separate compilation, and build artifacts

- **Status:** Open
- **Applies to:** Toolchain
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Source identity is discussed without defining compilation or linkage contracts.
- **What it blocks:** Cross-module compiler and artifact interoperability requirements.
- **Source references:** [architecture v5: Deferred Decision Areas](../../archive/foundational_architecture_v5.md#deferred-decision-areas), [migration guide §8](../../migration_guide.md#8-open-item-discipline)
- **Resolution or decision link:** None

### OPEN-MODULE-003 — Implementation authority beyond modules

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Modules may initially provide `internal` authority; need for multi-module authority groups is unproven.
- **What it blocks:** Nothing while module authority remains initial rule; future authority-group design.
- **Source references:** [architecture v5: Modules and implementation groups](../../archive/foundational_architecture_v5.md#modules-and-implementation-groups)
- **Resolution or decision link:** None

### OPEN-PACKAGE-001 — Publication and version management

- **Status:** Deferred
- **Applies to:** Toolchain
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Publication, version selection, and package-manager behavior are explicitly deferred.
- **What it blocks:** Distributed package management, not project-local module semantics.
- **Source references:** [syntax v2: Projects, Packages, and Modules](../../archive/syntax_v2.md#projects-packages-and-modules)
- **Resolution or decision link:** None

### OPEN-ENTRY-001 — Host entry-environment mappings

- **Status:** Open
- **Applies to:** Bridge, Toolchain
- **Affected chapters:** SPEC-04, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Entry environment syntax exists, but CLI, OS, ABI, and other host mappings are deferred to the representation boundary.
- **What it blocks:** Concrete host invocation and entry conformance.
- **Source references:** [syntax v2: Program entry](../../archive/syntax_v2.md#program-entry)
- **Resolution or decision link:** None

## Types, generics, and guarantees

### OPEN-TYPE-001 — Type identity and compatibility rules

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-05
- **Owner:** Unassigned
- **Why unresolved:** Nominality and stronger-guarantee substitution are established, but one precise compatibility relation is absent.
- **What it blocks:** Complete type checking and invalid-program classification.
- **Source references:** [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics)
- **Resolution or decision link:** None

### OPEN-TYPE-002 — Type checking and inference boundaries

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-05
- **Owner:** Unassigned
- **Why unresolved:** Sources give local inference examples without a complete rule for inferred versus required type information.
- **What it blocks:** Deterministic typing and diagnostics beyond documented examples.
- **Source references:** [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics)
- **Resolution or decision link:** None

### OPEN-CONVERSION-001 — Lossy semantic numeric conversion

- **Status:** Open
- **Applies to:** Semantic dialect
- **Affected chapters:** SPEC-05, SPEC-06
- **Owner:** Unassigned
- **Why unresolved:** Exact policy for conversions such as `real` to `int` is explicitly deferred.
- **What it blocks:** Result type, failure behavior, and diagnostics for lossy numeric conversion.
- **Source references:** [syntax v2: Type conversions](../../archive/syntax_v2.md#type-conversions)
- **Resolution or decision link:** None

### OPEN-GENERIC-001 — Exact generic-inference algorithm

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-05, SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Bidirectional constraints and ambiguity behavior are described by examples, not a complete solving algorithm.
- **What it blocks:** Predictable generic acceptance, ambiguity, and conflict diagnostics.
- **Source references:** [architecture v5: Generic inference](../../archive/foundational_architecture_v5.md#generic-inference), [syntax v2: Generics](../../archive/syntax_v2.md#generics), [migration guide §8](../../migration_guide.md#8-open-item-discipline)
- **Resolution or decision link:** None

### OPEN-GENERIC-002 — Associated types and values

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Concrete need exists only as a possible future simplification.
- **What it blocks:** Nothing in documented initial generic scope.
- **Source references:** [architecture v5: Initial scope](../../archive/foundational_architecture_v5.md#initial-scope)
- **Resolution or decision link:** None

### OPEN-GENERIC-003 — Arbitrary compile-time predicates

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Initial generics intentionally reuse interface and domain constraints.
- **What it blocks:** Generic relationships beyond compiler-understood domains.
- **Source references:** [architecture v5: Generic relationships](../../archive/foundational_architecture_v5.md#generic-relationships)
- **Resolution or decision link:** None

### OPEN-GENERIC-004 — Specialization hierarchies

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** No concrete semantic need justifies source-level specialization hierarchy.
- **What it blocks:** User-directed specialization semantics only.
- **Source references:** [architecture v5: Initial scope](../../archive/foundational_architecture_v5.md#initial-scope)
- **Resolution or decision link:** None

### OPEN-GENERIC-005 — Variadic generic parameter packs

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Variadic packs are outside documented initial generic scope.
- **What it blocks:** Variadic generic abstractions only.
- **Source references:** [architecture v5: Initial scope](../../archive/foundational_architecture_v5.md#initial-scope)
- **Resolution or decision link:** None

### OPEN-GUARANTEE-001 — Mechanically checked proof syntax

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Guarantee declaration and `by axiom` syntax exist, but the sources do not define explicit proof syntax.
- **What it blocks:** User-established non-trivial guarantees without trusted assertion.
- **Source references:** [syntax v2: Guarantees and Laws](../../archive/syntax_v2.md#guarantees-and-laws), [architecture v5: General semantic guarantees](../../archive/foundational_architecture_v5.md#general-semantic-guarantees-and-laws)
- **Resolution or decision link:** None

### OPEN-GUARANTEE-002 — Trusted-axiom policy

- **Status:** Open
- **Applies to:** Common, Bridge
- **Affected chapters:** SPEC-09, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** `by axiom` is explicit, but its trust boundary, availability, diagnostics, and downstream visibility are not specified.
- **What it blocks:** Safe use and auditing of programmer-asserted guarantees.
- **Source references:** [syntax v2: Guarantees and Laws](../../archive/syntax_v2.md#guarantees-and-laws), [architecture v5: Guarantee establishment at the bridge](../../archive/foundational_architecture_v5.md#guarantee-establishment-at-the-bridge)
- **Resolution or decision link:** None

### OPEN-NUMERIC-001 — Semantic-real range and exceptional results

- **Status:** Open
- **Applies to:** Semantic dialect
- **Affected chapters:** SPEC-05, SPEC-06
- **Owner:** Unassigned
- **Why unresolved:** Infinity is now bounds-only, but finite range, overflow, division-by-zero, and other exceptional-result behavior for semantic `real<P>` remain unspecified.
- **What it blocks:** Complete semantic-real evaluation and failure behavior.
- **Source references:** [architecture v5: Reals](../../archive/foundational_architecture_v5.md#reals), [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics)
- **Resolution or decision link:** [Bounds-only infinity](../../design/decisions/bounds-only-infinity.md)

### OPEN-STRING-001 — String access and counting operations

- **Status:** Deferred
- **Applies to:** Common, Semantic dialect
- **Affected chapters:** SPEC-05, SPEC-06
- **Owner:** Unassigned
- **Why unresolved:** `str` is established, but indexing, slicing, length/count units, iteration elements, and core operation contracts are not.
- **What it blocks:** Portable string manipulation APIs and expression semantics.
- **Source references:** [architecture v5: Strings](../../archive/foundational_architecture_v5.md#strings)
- **Resolution or decision link:** None

### OPEN-ENUM-001 — Enum metadata operations

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-05
- **Owner:** Unassigned
- **Why unresolved:** Enum declarations are established, but names, ordinal access, iteration, and other metadata operations have no canonical contracts.
- **What it blocks:** Portable enum metadata use.
- **Source references:** [syntax v2: Enums](../../archive/syntax_v2.md#enums)
- **Resolution or decision link:** None

### OPEN-OPERATOR-001 — Compound and in-place operators

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-03, SPEC-06, SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Basic operator syntax is established, but compound spellings such as `+=`, their inventory, evaluation, and mutation relationship are not.
- **What it blocks:** Compound/in-place operator syntax and semantics only.
- **Source references:** [syntax v2: Operators](../../archive/syntax_v2.md#operators), [architecture v5: Operators](../../archive/foundational_architecture_v5.md#operators)
- **Resolution or decision link:** None

### OPEN-PREDEFINED-001 — Predefined library inventories

- **Status:** Deferred
- **Applies to:** Common, Toolchain
- **Affected chapters:** SPEC-05, SPEC-06, SPEC-07, SPEC-09, Appendices
- **Owner:** Unassigned
- **Why unresolved:** The language mechanisms are classified, but canonical predefined functions, interfaces, semantic operations, resources, and prelude exposure remain incomplete.
- **What it blocks:** A complete portable predefined-library surface.
- **Source references:** [migration guide §3](../../migration_guide.md#3-documentation-model)
- **Resolution or decision link:** None

## Execution, ownership, and state

### OPEN-EXEC-001 — Evaluation order

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-06
- **Owner:** Unassigned
- **Why unresolved:** Operand, argument, initializer, statement, and control-flow evaluation order is not stated comprehensively.
- **What it blocks:** Observable execution semantics where effects, failures, moves, or cleanup interact.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution)
- **Resolution or decision link:** None

### OPEN-EXEC-002 — Temporary lifetime

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-06, SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Temporary access exists, but complete expression-temporary creation and destruction boundaries are missing.
- **What it blocks:** Lifetime checking and deterministic destruction of intermediate values.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution)
- **Resolution or decision link:** None

### OPEN-EXEC-003 — Cleanup on exit paths

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-06, SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Cleanup is deterministic, but exact order for return, recoverable failure, crash, and scope exit is incomplete.
- **What it blocks:** Observable resource lifetime and execution conformance.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution), [§6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** None

### OPEN-EXEC-004 — Failure and return completion behavior

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-06, SPEC-07
- **Owner:** Unassigned
- **Why unresolved:** Failure forms are named, but their interaction with return values, evaluation, unwinding, and callable completion is not complete.
- **What it blocks:** Full dynamic semantics for callable exits.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution), [syntax v2: Failure](../../archive/syntax_v2.md#failure)
- **Resolution or decision link:** None

### OPEN-OWNERSHIP-001 — Ownership escape rules

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Lifetime hierarchy exists, but all legal escapes from blocks, callables, allocators, and tasks are not enumerated.
- **What it blocks:** Complete borrow/ownership validation.
- **Source references:** [migration guide §6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** None

### OPEN-OWNERSHIP-002 — Alias behavior

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Shared authority and temporary access are described without complete alias creation, overlap, and invalidation rules.
- **What it blocks:** Sound mutable access and concurrency checking.
- **Source references:** [migration guide §6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** None

### OPEN-OWNERSHIP-003 — Refinement invalidation

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-05, SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Refinements are flow-sensitive, but mutation, aliases, calls, ownership actions, and concurrency invalidation are not fully defined.
- **What it blocks:** Sound reuse of established state guarantees.
- **Source references:** [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics), [§6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** None

### OPEN-OWNERSHIP-004 — Binding, value, authority, and storage relationship

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Sources distinguish bindings, live values, ownership, and allocator storage but do not provide one exact state model.
- **What it blocks:** Definite initialization, move/release behavior, rebinding, and allocator-backed lifetime rules.
- **Source references:** [migration guide §6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** None

### OPEN-STATE-001 — Aggregate state guarantees over fields

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-05, SPEC-08
- **Owner:** Unassigned
- **Why unresolved:** Field initialization and typestate exist, but rules for deriving aggregate state from field states and exposing outer-state guarantees are incomplete.
- **What it blocks:** Portable aggregate refinement based on partial or field-level state.
- **Source references:** [architecture v5: Initialization](../../archive/foundational_architecture_v5.md#initialization), [State refinement](../../archive/foundational_architecture_v5.md#state-refinement)
- **Resolution or decision link:** None

### OPEN-ALLOCATOR-001 — Allocator construction contract

- **Status:** Open
- **Applies to:** Common, Representation dialect
- **Affected chapters:** SPEC-03, SPEC-08, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Allocator contexts are established, but construction, required operations, failure behavior, and low-level implementation contracts are not.
- **What it blocks:** Implementable user-defined allocator creation and portable allocator contexts.
- **Source references:** [syntax v2: Allocator](../../archive/syntax_v2.md#allocator), [architecture v5: Allocator Contexts](../../archive/foundational_architecture_v5.md#allocator-contexts)
- **Resolution or decision link:** None

### OPEN-ALLOCATOR-002 — Standard allocator inventory

- **Status:** Deferred
- **Applies to:** Common, Toolchain
- **Affected chapters:** SPEC-08, Appendices
- **Owner:** Unassigned
- **Why unresolved:** Examples name allocator strategies, but no canonical predefined allocator set or availability contract exists.
- **What it blocks:** Reliance on portable predefined allocator names.
- **Source references:** [architecture v5: Allocator Contexts](../../archive/foundational_architecture_v5.md#allocator-contexts)
- **Resolution or decision link:** None

## Representation dialect and bridge

### OPEN-REPRESENTATION-001 — Raw bytes and explicit encodings

- **Status:** Open
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** The sources do not define the required vocabulary or semantics.
- **What it blocks:** Typed raw storage and explicit encoding contracts.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-002 — Raw pointers and addresses

- **Status:** Open
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** The sources do not define pointer/address vocabulary, validity, arithmetic, provenance, or lifetime rules.
- **What it blocks:** FFI, OS, hardware, and raw-memory semantics.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-003 — Alignment, layout, and packing

- **Status:** Open
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** The sources do not define explicit layout vocabulary or constraints.
- **What it blocks:** Exact storage-layout contracts and binary interoperability.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-004 — ABI and calling conventions

- **Status:** Open
- **Applies to:** Representation dialect, Bridge
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** The sources do not define ABI or calling-convention types.
- **What it blocks:** Foreign-call and host-boundary conformance.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** None

### OPEN-BRIDGE-001 — Bridge value mapping and guarantee establishment

- **Status:** Open
- **Applies to:** Bridge
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Architectural direction exists without concrete mapping contracts or validation mechanisms for all type families.
- **What it blocks:** Implementable conversion in both dialect directions.
- **Source references:** [architecture v5: Semantic/representation bridge](../../archive/foundational_architecture_v5.md#semanticrepresentation-bridge), [migration guide §6.11](../../migration_guide.md#611-representation-dialect-and-bridge)
- **Resolution or decision link:** None

### OPEN-BRIDGE-002 — Cross-bridge lifetime, cleanup, failure, and resource transfer

- **Status:** Open
- **Applies to:** Bridge
- **Affected chapters:** SPEC-07, SPEC-08, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Separate architectural statements exist, but one complete boundary contract is absent.
- **What it blocks:** Sound ownership and failure behavior across representation implementations.
- **Source references:** [architecture v5: Ownership across the bridge](../../archive/foundational_architecture_v5.md#ownership-across-the-bridge), [Failure semantics](../../archive/foundational_architecture_v5.md#failure-semantics)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-005 — Low-level concurrency primitives

- **Status:** Deferred
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-10, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Architecture permits lower-level mechanisms but leaves concrete primitives undefined.
- **What it blocks:** Direct representation-level synchronization APIs, not shared structured-concurrency rules.
- **Source references:** [architecture v5: Representation concurrency](../../archive/foundational_architecture_v5.md#concurrency-1)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-006 — Bitwise operator inventory

- **Status:** Deferred
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-02, SPEC-03, SPEC-06, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Syntax v2 reserves `^` for exponentiation and defers representation-level bitwise operators without choosing tokens, precedence, associativity, or operand constraints.
- **What it blocks:** Direct representation-level bitwise expressions only.
- **Source references:** [syntax v2: Operators](../../archive/syntax_v2.md#operators), [architecture v5: Low-Level / Representation Layer](../../archive/foundational_architecture_v5.md#low-level--representation-layer)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-007 — Additional numeric widths

- **Status:** Deferred
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-02, SPEC-03, SPEC-05, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** The portable baseline requires `i8/i16/i32/i64`, `u8/u16/u32/u64`, and `f16/f32/f64`; support and semantics for other `iN`, `uN`, and `fN` widths are undecided.
- **What it blocks:** Portable use of representation widths outside the required baseline.
- **Source references:** [architecture v5: Type-system distinction](../../archive/foundational_architecture_v5.md#type-system-distinction)
- **Resolution or decision link:** None

### OPEN-REPRESENTATION-008 — Volatile access

- **Status:** Deferred
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Volatile access is anticipated but its syntax, operations, ordering guarantees, and interaction with atomics are unspecified.
- **What it blocks:** Portable volatile device or foreign-memory access.
- **Source references:** [architecture v5: Type-system distinction](../../archive/foundational_architecture_v5.md#type-system-distinction)
- **Resolution or decision link:** None

## Concurrency and resources

### OPEN-CONCURRENCY-001 — Concurrent failure semantics

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why unresolved:** Task and scope results exist without complete multi-task recoverable and unrecoverable failure behavior.
- **What it blocks:** Deterministic structured-concurrency execution.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** None

### OPEN-CONCURRENCY-002 — Scope-exit cancellation

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why unresolved:** Sources do not decide whether or how unfinished tasks are cancelled by scope exit.
- **What it blocks:** Task lifetime, failure, cleanup, and ownership-return semantics.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** None

### OPEN-CONCURRENCY-003 — Task cleanup and ordering

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-08, SPEC-10
- **Owner:** Unassigned
- **Why unresolved:** Join behavior exists, but result availability, cleanup order, and interactions among tasks are incomplete.
- **What it blocks:** Observable task-scope completion semantics.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** None

### OPEN-CONCURRENCY-004 — Nested synchronization and deadlock rules

- **Status:** Open
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why unresolved:** Synchronization regions are abstract over lowering, but nesting, ordering, reentrancy, and deadlock-related semantics are absent.
- **What it blocks:** Safe composition of synchronization regions.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** None

### OPEN-CONCURRENCY-005 — Unstructured concurrency features

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why unresolved:** Channels, detached tasks, futures, general `async`/`await`, cancellation APIs, and rich dependency graphs await concrete need.
- **What it blocks:** Those higher-level features only.
- **Source references:** [architecture v5: Initial concurrency scope](../../archive/foundational_architecture_v5.md#initial-scope-1), [Deferred Decision Areas](../../archive/foundational_architecture_v5.md#deferred-decision-areas)
- **Resolution or decision link:** None

### OPEN-RESOURCE-001 — Resource instances and access modes

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-07
- **Owner:** Unassigned
- **Why unresolved:** Resource identities conservatively describe domains; finer instance or read/write guarantees lack demonstrated safe contracts.
- **What it blocks:** More precise external-effect overlap analysis only.
- **Source references:** [architecture v5: Resource inference and declared limits](../../archive/foundational_architecture_v5.md#resource-inference-and-declared-limits), [Deferred Decision Areas](../../archive/foundational_architecture_v5.md#deferred-decision-areas)
- **Resolution or decision link:** None

### OPEN-RESOURCE-002 — Canonical fundamental resource inventory

- **Status:** Deferred
- **Applies to:** Common, Toolchain
- **Affected chapters:** SPEC-07, Appendices
- **Owner:** Unassigned
- **Why unresolved:** Fundamental resources are compiler-known identities, but their canonical portable names and availability profiles are not enumerated.
- **What it blocks:** A complete portable inventory for `BEYOND<...>` declarations.
- **Source references:** [architecture v5: Trusted boundary and fundamental resources](../../archive/foundational_architecture_v5.md#trusted-boundary-and-fundamental-resources)
- **Resolution or decision link:** None

## Metaprogramming

### OPEN-META-001 — Reflection and structural compile-time iteration

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** Automatic compile-time evaluation is established; reflection and heterogeneous structural iteration await concrete need.
- **What it blocks:** Reflection-driven generation and structural metaprogramming only.
- **Source references:** [architecture v5: Compile-Time Evaluation and Metaprogramming](../../archive/foundational_architecture_v5.md#compile-time-evaluation-and-metaprogramming)
- **Resolution or decision link:** None

### OPEN-META-002 — Source and AST macros

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why unresolved:** General syntax generation is explicitly outside initial architecture pending concrete need.
- **What it blocks:** Macro and source-rewriting facilities only.
- **Source references:** [architecture v5: Compile-Time Evaluation and Metaprogramming](../../archive/foundational_architecture_v5.md#compile-time-evaluation-and-metaprogramming)
- **Resolution or decision link:** None
