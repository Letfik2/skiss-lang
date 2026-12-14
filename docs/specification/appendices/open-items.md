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

- **Status:** Resolved
- **Applies to:** Toolchain
- **Affected chapters:** All
- **Owner:** Unassigned
- **Why unresolved:** Resolved: the first compiler targets the full documented baseline, so every current open blocker must be specified rather than excluded.
- **What it blocks:** Nothing. Already-deferred items remain deferred until their final grouped review after all current open blockers are resolved.
- **Source references:** [Migration guide §1](../../migration_guide.md#1-purpose), [§7 Phase 5](../../migration_guide.md#phase-5--close-implementation-blockers)
- **Resolution or decision link:** [DEC-SCOPE-001](../../design/decisions/first-compiler-scope.md)

## Lexical structure and grammar

### OPEN-LEX-001 — Numeric-literal grammar

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Resolved with complete decimal and base-prefixed forms, contextual semantic numeric typing, representation-only suffixes, and malformed-literal diagnostics.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments), [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** [SPEC-02 numeric literal forms](../02-lexical-structure.md#numeric-literal-forms)

### OPEN-LEX-002 — String escaping and literal grammar

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Resolved with escaped double-quoted strings, the minimal escape set, Unicode-scalar validation, and explicit malformed-sequence rules.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments), [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** [SPEC-02 string literal forms](../02-lexical-structure.md#string-literal-forms)

### OPEN-LEX-003 — Statement and newline termination

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Resolved with grammar-sensitive significant newlines, no semicolons, explicit continuation contexts, and preservation of logical newlines within block comments.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments), [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** [SPEC-02 statement and newline termination](../02-lexical-structure.md#statement-and-newline-termination)

### OPEN-LEX-004 — Nested block comments

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-02
- **Owner:** Unassigned
- **Why unresolved:** Resolved with non-nesting block comments, first-closing-delimiter behavior, preserved logical newlines, and an unterminated-comment diagnostic.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Comments](../../archive/syntax_v2.md#comments)
- **Resolution or decision link:** [SPEC-02 comments](../02-lexical-structure.md#comments)

### OPEN-LEX-005 — Source encoding and Unicode policy

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-02
- **Owner:** Unassigned
- **Why unresolved:** Resolved with UTF-8 source, optional initial BOM, LF/CRLF normalization, invalid-encoding diagnostics, ASCII identifier grammar, and unrestricted Unicode text in comments and strings subject to their lexical rules.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.2](../../migration_guide.md#62-lexical-structure)
- **Resolution or decision link:** [SPEC-02 source encoding and identifiers](../02-lexical-structure.md#source-encoding-and-identifiers)

### OPEN-DIALECT-001 — Dialect file selection

- **Status:** Resolved
- **Applies to:** Toolchain, Semantic dialect, Representation dialect
- **Affected chapters:** SPEC-02, SPEC-03, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Resolved with `.skiss` semantic files, `.rskiss` representation files, extension-controlled selection, explicit handling for unknown extensions, and wrong-dialect diagnostics.
- **What it blocks:** Nothing.
- **Source references:** [architecture v5: Low-Level / Representation Layer](../../archive/foundational_architecture_v5.md#low-level--representation-layer), [migration guide §6.11](../../migration_guide.md#611-representation-dialect-and-bridge)
- **Resolution or decision link:** [SPEC-11 representation layer and dialect boundary](../11-representation-dialect-and-bridge.md#representation-layer-and-dialect-boundary)

### OPEN-PARSER-001 — Complete concrete grammar

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-02, SPEC-03, SPEC-06, SPEC-10, SPEC-11
- **Owner:** Unassigned
- **Why resolved:** [SPEC-03](../03-syntactic-grammar.md#compilation-units-and-file-roots) connects each root to the declaration, type, expression, statement and dialect productions. [Diagnostics](../03-syntactic-grammar.md#diagnostics-and-ambiguity) distinguish token boundaries, grouping and static restrictions.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.3](../../migration_guide.md#63-syntactic-grammar)
- **Resolution or decision link:** [Chapter readiness review](../../implementation/blockers.md#chapter-readiness-review)

### OPEN-PARSER-002 — Parsing ambiguities

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-03
- **Owner:** Unassigned
- **Why unresolved:** Resolved by restricting temporary tuples to direct multi-result transport with mixed declaration, assignment, and discard targets plus direct return forwarding. Assignment forms are statements only, `_` is a compiler-enforced discard target, and standalone expression statements are restricted to no-result invocations. See also `OPEN-PARSER-001`.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.3](../../migration_guide.md#63-syntactic-grammar)
- **Resolution or decision link:** None

## Names, modules, and programs

### OPEN-NAME-001 — Declaration order and forward references

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Resolved with order-independent module and member declarations, sequential local bindings and parameters, no self-reference from a new initializer, and feature-owned validation of dependency cycles.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Units](../../archive/syntax_v2.md#units-and-unit-conversions)
- **Resolution or decision link:** [SPEC-04 declaration order and local scope](../04-names-modules-and-programs.md#declaration-order-and-local-scope), [declaration dependency cycles](../04-names-modules-and-programs.md#declaration-dependency-cycles)

### OPEN-MODULE-001 — Name lookup and `use` resolution

- **Status:** Resolved
- **Applies to:** Common, Toolchain
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Resolved with leading `unqualified` project-table syntax, permanent `alias::Name` access, unique aliases, direct-only imports, defined shadowing and ambiguity behavior, lexical lookup, overload sets, explicit receiver access, and an acyclic `use` graph.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Projects, Packages, and Modules](../../archive/syntax_v2.md#projects-packages-and-modules), [architecture v5: Modules and implementation groups](../../archive/foundational_architecture_v5.md#modules-and-implementation-groups)
- **Resolution or decision link:** [SPEC-04 projects, packages, and modules](../04-names-modules-and-programs.md#projects-packages-and-modules), [scope lookup and overloads](../04-names-modules-and-programs.md#scope-lookup-and-overloads)

### OPEN-MODULE-002 — Linkage, separate compilation, and build artifacts

- **Status:** Resolved
- **Applies to:** Toolchain
- **Affected chapters:** SPEC-04
- **Owner:** Unassigned
- **Why unresolved:** Resolved by defining modules as source-level semantic units compiled through package source closure, with no language-level module artifact or cross-compiler linkage contract. Validated compiler caches remain implementation freedom.
- **What it blocks:** Nothing.
- **Source references:** [architecture v5: Deferred Decision Areas](../../archive/foundational_architecture_v5.md#deferred-decision-areas), [migration guide §8](../../migration_guide.md#8-open-item-discipline)
- **Resolution or decision link:** [SPEC-04 compilation and module artifacts](../04-names-modules-and-programs.md#compilation-and-module-artifacts)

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

- **Status:** Resolved
- **Applies to:** Bridge, Toolchain
- **Affected chapters:** SPEC-04, SPEC-11
- **Owner:** Unassigned
- **Why resolved:** Entry signatures are the authoritative host contract. Every package declares exactly one non-empty `entries` block whose validated allowlist is its complete host-facing surface. Default and explicit selection rules are defined. Reusable APIs remain public source-module declarations; no separate closed or non-invocable package form exists. Exact external API/CLI spelling is separately deferred under `OPEN-TOOLING-001`.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Program entry](../../archive/syntax_v2.md#program-entry)
- **Resolution or decision link:** [SPEC-04: Program-entry syntax and boundary](../04-names-modules-and-programs.md#program-entry-syntax-and-boundary)

### OPEN-TOOLING-001 — External entry API and CLI spelling

- **Status:** Deferred
- **Applies to:** Toolchain
- **Affected chapters:** SPEC-04, implementation documentation
- **Owner:** Unassigned
- **Why unresolved:** Entry descriptors and validation semantics are defined, but concrete command-line flags, embedding API shapes, generated-launcher interfaces, and host-specific encodings should be selected with implementation evidence.
- **What it blocks:** Standardized external invocation UX and API compatibility, not entry language semantics or compiler discovery.
- **Source references:** [SPEC-04 program-entry syntax and boundary](../04-names-modules-and-programs.md#program-entry-syntax-and-boundary)
- **Resolution or decision link:** None

## Types, generics, and guarantees

### OPEN-TYPE-001 — Type identity and compatibility rules

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-05
- **Owner:** Unassigned
- **Why resolved:** Named types remain nominal; arrays use compatible elements plus equal rank and provably equal dimensions; anonymous sums use subset compatibility; and established source guarantees must imply destination requirements. Ownership/access checks remain governed by chapter 8, and compatibility invokes no user-defined conversions.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics)
- **Resolution or decision link:** [SPEC-05: Type identity and compatibility](../05-types-and-static-semantics.md#type-identity-and-compatibility)

### OPEN-TYPE-002 — Type checking and inference boundaries

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-05
- **Owner:** Unassigned
- **Why resolved:** Public/module and callable contract types are explicit, `:=` requires a manifest complete type, and expected types propagate only through immediate expression context. Later statements and callable bodies never infer declaration signatures; overload and generic inference require one unique result without ranking.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics)
- **Resolution or decision link:** [SPEC-05: Type-checking and inference boundaries](../05-types-and-static-semantics.md#type-checking-and-inference-boundaries)

### OPEN-CONVERSION-001 — Lossy semantic numeric conversion

- **Status:** Resolved
- **Applies to:** Semantic dialect
- **Affected chapters:** SPEC-05, SPEC-06
- **Owner:** Unassigned
- **Why resolved:** `real<P>` to `int` is exact-only, with `InexactConversion` for an unproved non-integral value. Deliberate loss uses compiler-owned `floor`, `ceil`, `truncate`, and nearest-ties-away `round` operations. Arbitrary-magnitude semantic integers eliminate a separate range failure.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Type conversions](../../archive/syntax_v2.md#type-conversions)
- **Resolution or decision link:** [SPEC-06: Type conversions](../06-expressions-and-execution.md#type-conversions)

### OPEN-GENERIC-001 — Exact generic-inference algorithm

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-05, SPEC-09
- **Owner:** Unassigned
- **Why resolved:** The compiler gathers constraints from all arguments and immediate result context, performs nominally preserving structural pattern matching, solves each symbol once to one exact type or symbolic value expression, and then checks interface, domain, and relational constraints. No defaulting, search, or ranking occurs; zero solutions conflicts and multiple or incomplete solutions are ambiguous.
- **What it blocks:** Nothing.
- **Source references:** [architecture v5: Generic inference](../../archive/foundational_architecture_v5.md#generic-inference), [syntax v2: Generics](../../archive/syntax_v2.md#generics), [migration guide §8](../../migration_guide.md#8-open-item-discipline)
- **Resolution or decision link:** [SPEC-09: Generic inference](../09-generics-operations-and-units.md#generic-inference)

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

- **Status:** Deferred
- **Applies to:** Common
- **Affected chapters:** SPEC-09
- **Owner:** Unassigned
- **Why deferred:** First-version guarantees use automatic compiler establishment or project-authorized `by axiom`. A restricted proof block with equational reasoning, finite cases, and structural induction appears useful but carries substantial language and implementation cost and must be justified by concrete unmet proof needs.
- **What it blocks:** Mechanically checked programmer-guided proofs beyond automatic establishment; it does not block the first-version guarantee contract.
- **Source references:** [syntax v2: Guarantees and Laws](../../archive/syntax_v2.md#guarantees-and-laws), [architecture v5: General semantic guarantees](../../archive/foundational_architecture_v5.md#general-semantic-guarantees-and-laws)
- **Resolution or decision link:** [Restricted proof-block proposal](../../design/proposals/restricted-proof-blocks.md)

### OPEN-GUARANTEE-002 — Trusted-axiom policy

- **Status:** Resolved
- **Applies to:** Common, Bridge
- **Affected chapters:** SPEC-09, SPEC-11
- **Owner:** Unassigned
- **Why resolved:** Guarantee kinds are compiler-owned. `by axiom` is an error unless the project explicitly opts in, after which each occurrence is a mandatory warning. Axiom provenance propagates through derived and exported guarantees; tooling reports reliance chains. Axioms cannot override structural type, initialization, ownership, or lifetime validity.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Guarantees and Laws](../../archive/syntax_v2.md#guarantees-and-laws), [architecture v5: Guarantee establishment at the bridge](../../archive/foundational_architecture_v5.md#guarantee-establishment-at-the-bridge)
- **Resolution or decision link:** [Trusted-axiom decision](../../design/decisions/trusted-axioms.md), [SPEC-09 guarantees](../09-generics-operations-and-units.md#guarantees-and-laws)

### OPEN-NUMERIC-001 — Semantic-real range and exceptional results

- **Status:** Resolved
- **Applies to:** Semantic dialect
- **Affected chapters:** SPEC-05, SPEC-06
- **Owner:** Unassigned
- **Why resolved:** Semantic `real<P>` has positive decimal significant-digit precision, finite values with arbitrary decimal exponent, nearest-ties-away materialization, one zero, and no overflow, underflow, NaN, or infinity values. Invalid operations produce typed ordinary errors unless operand guarantees prove validity; representation numeric types retain their sized-format semantics.
- **What it blocks:** Nothing.
- **Source references:** [architecture v5: Reals](../../archive/foundational_architecture_v5.md#reals), [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics)
- **Resolution or decision link:** [SPEC-05: Reals](../05-types-and-static-semantics.md#reals), [Bounds-only infinity](../../design/decisions/bounds-only-infinity.md)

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

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-06
- **Owner:** Unassigned
- **Why resolved:** Statements and expression components evaluate left-to-right with explicit short-circuiting. Assignment evaluates destination places before one complete RHS evaluation and commits left-to-right; overlapping multi-target destinations require proven disjointness. Reordering is permitted only when observationally equivalent.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution)
- **Resolution or decision link:** [SPEC-06: Evaluation order and assignment commit](../06-expressions-and-execution.md#evaluation-order-and-assignment-commit)

### OPEN-EXEC-002 — Temporary lifetime

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-06, SPEC-08
- **Owner:** Unassigned
- **Why resolved:** Temporary access ends at last semantic use; owned temporaries persist to the full-expression boundary and clean in reverse creation order unless transferred. Full-expression boundaries and allocator-constrained storage reclamation are defined.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution)
- **Resolution or decision link:** [SPEC-06: Temporary lifetimes](../06-expressions-and-execution.md#temporary-lifetimes)

### OPEN-EXEC-003 — Cleanup on exit paths

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-06, SPEC-08
- **Owner:** Unassigned
- **Why resolved:** Every exited scope cleans innermost-first and reverse successful-initialization order. Results transfer before local cleanup. Normal exits, propagation, and crash unwinding share the deterministic ordering, including partially initialized aggregates.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution), [§6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** [SPEC-06: Completion and cleanup order](../06-expressions-and-execution.md#completion-and-cleanup-order)

### OPEN-EXEC-004 — Failure and return completion behavior

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-06, SPEC-07
- **Owner:** Unassigned
- **Why resolved:** Return and `try` propagation evaluate and transfer outgoing values before deterministic cleanup. `crash` is uncatchable, unwinds and cleans before host completion, preserves the original crash as primary when cleanup also crashes, and records later crashes as secondary diagnostics.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.6](../../migration_guide.md#66-expressions-and-execution), [syntax v2: Failure](../../archive/syntax_v2.md#failure)
- **Resolution or decision link:** [SPEC-06: Completion and cleanup order](../06-expressions-and-execution.md#completion-and-cleanup-order)

### OPEN-OWNERSHIP-001 — Ownership escape rules

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-08
- **Owner:** Unassigned
- **Why resolved:** Temporary access cannot escape its operation/full-expression; owned escape requires compatible authority and lifetime transfer; storage cannot outlive its allocator; unique state may relocate to a longer-lived allocator while shared state must become unique or be copied; parameter and task escape rules are explicit.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** [SPEC-08: Lifetime hierarchy](../08-ownership-lifetimes-and-state.md#lifetime-hierarchy)

### OPEN-OWNERSHIP-002 — Alias behavior

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-08
- **Owner:** Unassigned
- **Why resolved:** Only `share` creates persistent whole-value aliases. Const accesses may overlap; mutable temporary access is exclusive; ownership actions cannot conflict with live access; projections are disjoint only when proven; shared mutation remains sequential unless SPEC-10 synchronization permits concurrency.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** [SPEC-08: Temporary access](../08-ownership-lifetimes-and-state.md#temporary-access)

### OPEN-OWNERSHIP-003 — Refinement invalidation

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-05, SPEC-08
- **Owner:** Unassigned
- **Why resolved:** Refinements attach to semantic state versions. Mutation preserves invariant facts, transforms derivable facts, removes only facts it may falsify, then adds postconditions; opaque mutation is conservative. Copy, move, release, aliases, control-flow merge, and joined concurrency have defined transfer behavior.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.5](../../migration_guide.md#65-types-and-static-semantics), [§6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** [SPEC-08: State refinement](../08-ownership-lifetimes-and-state.md#state-refinement)

### OPEN-OWNERSHIP-004 — Binding, value, authority, and storage relationship

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-08
- **Owner:** Unassigned
- **Why resolved:** Bindings hold initialization state and authority; semantic values/state are distinct from names and storage; persistent authority is unique or shared; access is orthogonal; allocator storage has its own lifetime. Move, copy, share, release, rebinding, `final`, argument transfer, fresh results, and implicit return transfer have explicit transitions.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.8](../../migration_guide.md#68-ownership-lifetimes-and-state)
- **Resolution or decision link:** [SPEC-08: Exact state model](../08-ownership-lifetimes-and-state.md#exact-state-model)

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

- **Status:** Resolved
- **Applies to:** Common, Representation dialect
- **Affected chapters:** SPEC-03, SPEC-08, SPEC-11
- **Owner:** Unassigned
- **Why resolved:** Allocator registration, construction, scope, result placement, task inheritance, cleanup, provider access, region authority, five-method interface, optional-operation behavior, ordered fallback, and concurrency checking are defined. `Allocator<mode>` fallibility is explicitly declared and is never inferred or strengthened by provider or fallback composition; exhausted fallible requests expose `error<Allocation>`, while exhausted infallible requests crash.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Allocator](../../archive/syntax_v2.md#allocator), [architecture v5: Allocator Contexts](../../archive/foundational_architecture_v5.md#allocator-contexts)
- **Resolution or decision link:** [DEC-PROTOCOL-001](../../design/decisions/protocol-registration.md), [SPEC-08: Allocator-context syntax](../08-ownership-lifetimes-and-state.md#allocator-context-syntax), [SPEC-08: Allocator Contexts](../08-ownership-lifetimes-and-state.md#allocator-contexts), [SPEC-11: Allocators](../11-representation-dialect-and-bridge.md#allocators)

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

- **Status:** Resolved
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Resolved: raw-byte mechanics use `byte`, whole-owned fixed arrays, and bounded `MemoryRegion` operations without spans. Encoded storage remains ordinary library-defined representation code rather than a compiler-known aggregate; the core library supplies ASCII, UTF-8, UTF-16LE/BE, and UTF-32LE/BE with explicit validation and errors, while framing remains a separate bridge contract. DEC-PROTOCOL-003 subsequently extends the conversion mechanism: bridge encoding from `str` uses regular `to` with an encoded result-type target through a compiler-owned protocol that libraries implement and register. [SPEC-11](../11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) defines state access, registration selection and validation.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** [SPEC-11 semantic values in the representation dialect](../11-representation-dialect-and-bridge.md#semantic-values-in-the-representation-dialect), [SPEC-11 initialization and raw storage](../11-representation-dialect-and-bridge.md#initialization-and-raw-storage), [DEC-PROTOCOL-003 registered text-encoding conversions](../../design/decisions/registered-text-encoding-conversions.md)

### OPEN-REPRESENTATION-002 — Raw pointers and addresses

- **Status:** Resolved
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why resolved:** The universal `Address` and general-purpose `Pointer<T>` proposal is superseded. C ABI pointer and address carriers are sealed from ordinary Skiss but may appear as block-local header-derived types and temporary values in an inspectable `foreign C` adapter. They may persist as [private resource or provider backing](../11-representation-dialect-and-bridge.md#private-resource-backing) accessible only to the originating implementation. The profile-derived qualifier uses `C::name` for named entities/types and `C::(...)` for composed C type-names; the latter accepts the selected profile's complete type-name grammar but no expression or declaration. C carriers are opaque transport values with no direct computation. Only aggregate-member and bounds-checked fixed-array projections are available, and those remain sealed carriers; C pointers have no direct dereference or indexing. Outbound const-pointer conversion establishes read-only access over the source extent; writable conversion additionally requires exact representation, alignment, extent, and mutable authority, with C-local output translation used otherwise. Calls are non-retaining by default. Longer outbound retention requires unique backing-storage transfer into a concrete `ForeignMemoryHandle` or a representation-owned copy held by that handle; retained shared borrowing is unavailable. Ordinary ownership flow declares retention without new syntax or external metadata, and successful provider adoption is the trusted assertion that foreign access ended before exclusive ownership enters the returned region. Inbound `to` conversion remains target-led for Skiss values with their complete target contracts, absence, and nominal resources. Target shape and header helpers supply the required counts for the reviewed copies. Direct conversion cannot construct `MemoryRegion`; transferred ownership uses the separate `ForeignMemoryProvider.adopt` boundary, with `release` handing storage back through the matching foreign contract. Address types required outside C interoperation remain address-space-specific. Header-declared C objects are sealed places supporting qualified read, compatible write, and existing explicit pointer conversion; volatile, atomic, and thread-local access is deferred. Initial callbacks are synchronous, non-retained, call-bounded, and invoked only on the same thread that entered C. Callback conversion uses an adapter-local noncapturing callable plus explicit full function-pointer target `to C::(...)`; bare `to C` and implicit contextual conversion are invalid. Recoverable callback failures must be handled and translated inside the callback; callback `crash` terminates at the ABI boundary. C function-pointer carriers require explicit conversion to a local `BEYOND` callable; null maps to `BadConversion`, and direct carrier invocation is invalid. P5-FOREIGN-EMPTY-01 resolves copied nonoptional zero-element arrays: null and non-null source pointers both produce an empty array without source reads, ownership transfer, or foreign-storage release. Positive-element null targets retain BadConversion; optional-target absence is unchanged; native incoming borrowed access is superseded by the helper-based policy below. P5-FOREIGN-CONSTRUCT-01 accepts privileged construction within foreign adoption from explicit pointer and byte length, bound to the consumed handle and registered provider, with existing metadata and BadConversion validation contracts. P5-FOREIGN-CONSTRUCT-02 selects the bodyless compiler-provided function `makeMemoryRegion(pointer, byteLength)` with result `MemoryRegion | error<BadConversion>` and ordinary invocation/propagation. The byte-length parameter is u64 and lifecycle follows ordinary ownership and established provider cleanup. The function is `compiler BEYOND` and accepts supported sealed C data pointers, including void* and object pointers, for writable exclusively owned storage. Function pointers and integers are ineligible; pointed-to const is not silently removed and deferred volatile/atomic access is not introduced. Ineligible argument types are compile errors; detected invalid conversion conditions produce BadConversion. Foreign storage validity, actual extent, exclusive ownership, and release provenance remain trusted provider obligations, not universally detectable pointer errors. P5-FOREIGN-EMPTY-02 permits zero-byte adopted regions from null or non-null eligible pointers, with no byte-access authority and normal provider cleanup; positive-length null construction yields BadConversion. Native incoming borrowed-access syntax is no longer required. See [foreign blocks and carrier syntax](../03-syntactic-grammar.md#foreign-blocks-and-carrier-syntax).
- **Validation:** All seven [foreign subsections](../../implementation/worklist/blockers/representation-002/README.md) have worked cases in SPEC-11, including [both call directions](../11-representation-dialect-and-bridge.md#callbacks-and-indirect-c-calls). P5-FOREIGN-AUDIT-03 selects compatible C calls for foreign-owned storage. The [dialect checks](../03-syntactic-grammar.md#dialect-checks) cover explicit conversions, carrier scope and provider-bound construction. Callback authority is bounded by the receiving call.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** [Foreign cases](../11-representation-dialect-and-bridge.md#c-scalar-and-projection-cases) and [adoption](../11-representation-dialect-and-bridge.md#region-construction-during-foreign-adoption)

### OPEN-REPRESENTATION-003 — Alignment, layout, and packing

- **Status:** Resolved
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why resolved:** Representation structs retain compiler-controlled semantic-style layout by default. `ordered<N> struct` fixes declaration order and aggregate alignment, inserts no implicit padding, and uses anonymous `_: byte[K]` segments for explicit padding; derived size must be divisible by `N`. Native packed-field access remains safe through compiler-tracked storage alignment, while unsatisfied alignment-dependent operations require adaptation or a compile error. Ordered fields require fixed representation extents; native sums handle mutually exclusive alternatives, and runtime-sized arrays use ordinary compiler-chosen representation or bounded views rather than flexible ordered tails. C aggregates and unions are sealed ABI carriers mapped at the foreign boundary; an ordered struct does not implicitly become one. Observable/exported padding is canonically zeroed; layout values are inspectable and testable without inline offset/size assertions. The provisional raw-memory model adds no public nominal `ByteExtent` or `Alignment` types: memory contracts use ordinary representation integers checked against canonical compiler-internal extent and alignment domains. Subsequent selections below define request construction and layout inspection. All four [layout subsections](../../implementation/worklist/blockers/representation-003/README.md) have worked cases in SPEC-11. [SPEC-03](../03-syntactic-grammar.md#dialect-roots-and-ordered-layout) integrates ordered declarations, padding and ordinary query calls. C aggregate access is already defined by explicit sealed projections and constituent conversions, not a pending automatic aggregate-descriptor mechanism. Native sub-byte storage is separately deferred under `OPEN-REPRESENTATION-009`.
- **Confirmed progress:** P5-ALIGNMENT-01 selects target-supported positive powers of two as the shared alignment domain across ordered layout and memory-management contracts. Zero, negative values, non-powers, and unsupported powers are invalid. P5-MEMORY-01/02 subsequently select checked MemoryRequest construction with BadConversion and positive minimum request extents; zero requests are invalid for now. P5-LAYOUT-01, after clarification, permits field-offset inspection on both ordered and default-layout representation structs without default-layout stability guarantees. Subsequent factory, metadata, and size/alignment/field-offset selections appear below. See [DEC-LAYOUT-001](../../design/decisions/power-of-two-alignment.md) and [DEC-LAYOUT-002](../../design/decisions/checked-memory-requests-and-layout-inspection.md).
- **What it blocks:** Nothing.
- **Confirmed factory and metadata declarations:** P5-MEMORY-03 and P5-COMPILER-01 accept `compiler MAPPING makeMemoryRequest(extent: u64, alignment: u64) -> MemoryRequest | error<BadConversion>` on 2026-10-12. P5-MEMORY-04 accepts extent()/alignment() compiler MAPPING methods on MemoryRequest and MemoryRegion with temporary const receivers and u64 results. The typed contracts and documented behavior remain inspectable, with no Skiss implementation bodies. Existing bodyless numeric operations also use the compiler modifier; plain protocol declarations remain selected. See [DEC-LAYOUT-002](../../design/decisions/checked-memory-requests-and-layout-inspection.md) and [DEC-COMPILER-001](../../design/decisions/compiler-owned-bodyless-callables.md).
- **Confirmed field selection:** Field-offset inspection uses `value.byteOffset("fieldName")` with a compile-time string naming a visible stored field of the receiver. The compiler checks the name and ordinary field visibility; runtime name lookup, first-class field values, and a dedicated field-identity selector are not introduced. The string contains one field name resolved through ordinary visible member lookup, including unambiguous promoted stored fields declared with `<-`. Dotted paths are not supported. The selected field must lie within the receiver's direct representation; promotion does not establish physical flattening or access to separately allocated storage. Offsets are relative to the queried receiver, including any enclosing inline field offsets. Invalid, inaccessible, ambiguous, or physically inapplicable selections are compile errors. `byteOffset` is a bodyless `compiler MAPPING` method with a temporary const receiver and no recoverable errors. Its result type is `u64`, consistent with the other layout and memory-extent queries.
- **Confirmed query operands and size meaning:** P5-LAYOUT-02 selects instance-based public layout inspection for fixed-size and runtime-dependent representations. Tooling can obtain fixed layout information from source/compiler data without a public type-designator query form. P5-LAYOUT-03 selects direct representation bytes including inline fields/elements and padding, excluding separately allocated owned backing and recursive memory accounting. `value.byteSize()` and `value.byteAlignment()` are bodyless `compiler MAPPING` methods with temporary const receivers, `u64` results, no recoverable errors, and ordinary member-conflict/overload rules. Alignment reports required representation alignment when independently stored, not current storage alignment. Size and alignment queries apply to ordinary representation-side values, including scalars, structs, arrays, and sums, when their concrete representation is known. Field-offset queries remain restricted to visible stored struct fields under the existing selection rules. Semantic code and sealed C carriers do not gain access to these queries. See [instance queries](../11-representation-dialect-and-bridge.md#instance-size-and-required-alignment) and [stored field offsets](../11-representation-dialect-and-bridge.md#stored-field-offsets).
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** [Ordered layout](../11-representation-dialect-and-bridge.md#ordered-layout-and-packed-access) and [memory metadata](../11-representation-dialect-and-bridge.md#memory-request-and-region-metadata-cases)

### OPEN-REPRESENTATION-004 — ABI and calling conventions

- **Status:** Resolved
- **Applies to:** Representation dialect, Bridge
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Resolved by `DEC-ABI-001`: target-selected header-backed C profile; representation-only repeatable `foreign C` blocks; sealed carriers; ordinary module exports; explicit `BEYOND`; ordinary error and initialization rules; fixed generated variadic calls; no cross-boundary unwind; explicit callbacks and indirect-call conversion; and no implicit C/Skiss conversion. Header-declared objects are sealed places supporting compatible access. Adapter grammar is closed: ordinary representation syntax plus the enumerated foreign operations only. C bit-fields require typed accessors, flexible-array tails require bounded storage access, and incomplete aggregates cannot be materialized. Unsupported C expressions use typed header helpers or compiled shims. Pointer mapping, temporary access, aggregate layout, and semantic bridge questions remain tracked by their own open items and do not leave the C calling convention undefined.
- **What it blocks:** Nothing.
- **Source references:** [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords)
- **Resolution or decision link:** [DEC-ABI-001 C ABI foreign-binding and sealed-carrier model](../../design/decisions/c-abi-foreign-bindings.md), [PROP-ABI-001 provisional ABI interop architecture](../../design/proposals/abi-interop-architecture.md)

### OPEN-FOREIGN-001 — Narrower foreign callable contracts

- **Status:** Deferred
- **Applies to:** Representation dialect, Bridge
- **Affected chapters:** SPEC-03, SPEC-07, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** Direct C foreign callables are conservatively restricted to explicit `BEYOND` declarations because the compiler cannot inspect their implementations. Whether an explicitly trusted `MAPPING` or `WITHIN` foreign contract can earn inclusion requires concrete use cases and a sound audit model.
- **What it blocks:** Direct use of C implementations from `MAPPING` or `WITHIN` call graphs. It does not block C interoperation through `BEYOND` bindings and wrappers.
- **Source references:** [SPEC-07 trusted boundary and fundamental resources](../07-callables-effects-and-errors.md#trusted-boundary-and-fundamental-resources), [SPEC-11 initial C ABI profile and foreign-binding context](../11-representation-dialect-and-bridge.md#initial-c-abi-profile-and-foreign-binding-context)
- **Resolution or decision link:** [DEC-ABI-001 C ABI foreign-binding and sealed-carrier model](../../design/decisions/c-abi-foreign-bindings.md)

### OPEN-BRIDGE-001 — Bridge value mapping and guarantee establishment

- **Status:** Resolved
- **Applies to:** Bridge
- **Affected chapters:** SPEC-11
- **Owner:** Unassigned
- **Confirmed implementation selection (2026-11-18):** DEC-BRIDGE-001 selects implementations from existing package roots and their transitive module closure. Every included bridge declaration requires exactly one matching implementation, even when unused; missing or ambiguous implementations are compile errors. Project-table availability alone does not select a backend. No separate bridge-selection configuration or usage analysis is introduced. SPEC-11 owns the rules and conformance cases.
- **Confirmed text-conversion progress (2026-10-11):** [DEC-PROTOCOL-003](../../design/decisions/registered-text-encoding-conversions.md) selects registered compiler-mediated text conversion through ordinary `to`, with `TextEncoding<E, S, D>` accepted under P5-TEXT-13. One library implementation supplies both directions; encoded type E selects exactly one accessible live registration under ordinary function access and lifetime rules. Variants use distinct nominal encoded types. The compiler traverses/constructs str and drives domain-refined u32 scalar hooks using fresh private state. [SPEC-11](../11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) owns accepted signatures, ordinary ownership/failure integration, and representative conformance cases. The [numeric and aggregate cases](../11-representation-dialect-and-bridge.md#cross-dialect-conversion-coverage-and-shared-types) use ordinary calls, explicit conversions and field initializers.
- **Confirmed text-validation progress (2026-10-11):** P5-TEXT-07 selects explicitly checked registered text `to` with ordinary declared errors under DEC-PROTOCOL-003. P5-TEXT-08 selects the existing `BadConversion` identity for both malformed encoded input and unrepresentable target text, with allocation retaining its separate contract. This is a text-specific extension to DEC-BRIDGE-004's proof-only conversion policy. Numeric and other logical mappings retain their existing requirements; implicit validation, undeclared bridge errors, and silent replacement remain prohibited. Complete typed hook/result contracts are still open.
- **Confirmed text-effect progress (2026-10-11):** P5-TEXT-09 selects fixed WITHIN declarations and invocation contracts for encoding hooks. Codec algorithms manipulate explicit conversion state without ambient effects or foreign C calls; ordinary allocation/MAPPING and concurrency checks remain in force. Universal BEYOND bridge lifecycle contracts are unchanged.
- **Confirmed text-hook organization (2026-10-11):** P5-TEXT-10/11/13 accept beginEncode, encodeScalar, finishEncode, beginDecode, and decodeScalar with ordinary u32 Unicode scalar-domain inputs/outputs and fixed WITHIN contracts. Final decoding validation occurs before none; no finish-decoding hook exists. E, S and D are generic type parameters, while state arguments are fresh runtime objects. The typed receiver/input/state ownership and explicit error sums are accepted, with ordinary scalar refinement, allocator handling, and cleanup. [PROP-TEXT-001](../../design/proposals/text-encoding-protocol.md) preserves the accepted discussion; SPEC-11 is canonical.
- **Confirmed text-registration access (2026-10-11):** P5-TEXT-12 selects the same access rules as functions, reusing SPEC-04 lexical/module visibility, qualification, direct imports, and normal name shadowing. Registrations must additionally be proved live under their existing contract. Compilation closure does not grant otherwise unavailable access; no separate codec lookup layer, registration-order priority, or encoded-type proximity preference is selected.
- **Why resolved:** `DEC-BRIDGE-001` establishes paired, explicitly linked callable declarations: an authoritative semantic-facing contract in `.skiss` and a representation implementation in `.rskiss`, with each half restricted to its own dialect's types. The representation declaration explicitly names the semantic contract it implements; the semantic declaration does not name or depend on its backend. Each required contract must resolve to exactly one selected implementation for the compilation target. `DEC-BRIDGE-002` provisionally establishes explicit whole-boundary N:M mapping rather than positional correspondence, allowing one semantic value or resource to map to several representation components and vice versa. `DEC-BRIDGE-003` supplies the retained bridge/implements-bridge declaration vocabulary. DEC-BRIDGE-011 supersedes its restricted declarative body model: bridge implementations use ordinary callable bodies, scope, evaluation order, control flow, mutation, and error handling, subject to the existing type, dialect, effect, and boundary contracts. `DEC-BRIDGE-004` requires every logical bridge mapping to be statically proven total; data-dependent validation occurs before crossing, and operational materialization exposes only explicitly declared ordinary errors. The semantic bridge adds no implicit `BadConversion`. C foreign callables expose only shared and representation-dialect types available in `.rskiss`; `foreign` is invalid in semantic source and grants no access to semantic-only `int`, `real<P>`, or `str`. Included headers provide block-local C entities for inspectable adapter bodies, and profile-derived `C::name` and `C::(...)` spelling identifies named and composed C types. Every conversion between a sealed C carrier and a Skiss representation value requires explicit `to`; contextual typing never assumes identity, although an exact mapping may be zero-cost and exclude conversion error. C carriers otherwise remain opaque except for aggregate-member and bounds-checked fixed-array projections, which still require `to` before Skiss computation; C pointers have no direct dereference or indexing. Defined value-dependent foreign mappings produce `BadConversion` inside the adapter and must be handled or exposed through the representation-facing result before semantic bridging; independent failures retain their existing identities, and undefined or uncertain mappings are compile errors. C integers are not automatically interpreted as booleans, enums, text, or other higher-level values. Semantic conversion belongs to the separate bridge, including materialization of explicit encoded/framed text before a foreign adapter derives compatible C access. Foreign pointer conversion is target-led, with compiler-owned supplemental boundary facts only where the source and target do not determine enough; that metadata neither exposes nor initializes target internals. `DEC-BRIDGE-006`, as corrected by the user, pairs opaque semantic `bridge struct` declarations with explicit representation `implements bridge struct` definitions, with no semantic-added fields or methods. DEC-BRIDGE-008 selects the nested bridge-method declaration layout, with signature-only semantic members and local representation member names resolved within the explicitly paired enclosing type. DEC-BRIDGE-009 selects direct invocation and named converted-component bindings with mandatory explicit semantic-facing parameters on representation bridge declarations. Semantic-only values are privileged only inside each implements-bridge callable; direct forwarding into other calls or use outside that context is invalid. Mirrored semantic result types and bridge-local construction of the declared result are confirmed; publishing it to semantic code does not grant ordinary representation access to that value. [Bridge declaration matching](../11-representation-dialect-and-bridge.md#matching-bridge-declarations-to-implementations) requires identical parameter and generic names. Type references use ordinary lookup and must resolve to the same identities. DEC-BRIDGE-010 confirms that a bridge declaration and its implementation describe one type or callable with one selected implementation. A File method already has a File receiver and requires no self-conversion. DEC-BRIDGE-012 settles conversion coverage for all documented dialect differences, unchanged shared-type use without explicit translation, ordinary aggregate handling, and reuse of ordinary callable rules. The [aggregate cases](../11-representation-dialect-and-bridge.md#shared-values-and-aggregate-components) complete the paper examples. The [bridge productions](../03-syntactic-grammar.md#bridge-contracts-and-implementations) use ordinary signatures and bodies with pairing, guarantee and authority checks. No separate bridge body, aggregate mapper, generic-matching system, or ordinary programming semantics is required.
- **What it blocks:** Nothing.
- **Source references:** [architecture v5: Semantic/representation bridge](../../archive/foundational_architecture_v5.md#semanticrepresentation-bridge), [migration guide §6.11](../../migration_guide.md#611-representation-dialect-and-bridge)
- **Resolution or decision link:** [DEC-BRIDGE-001 paired bridge declarations](../../design/decisions/bridge-declaration-pairing.md), [DEC-BRIDGE-002 whole-boundary bridge mapping](../../design/decisions/whole-boundary-bridge-mapping.md), [DEC-BRIDGE-003 declarative bridge endpoint mapping](../../design/decisions/declarative-bridge-mapping.md), [DEC-BRIDGE-004 proof-only logical bridge mapping](../../design/decisions/proof-only-bridge-mapping.md), [DEC-BRIDGE-006 opaque bridged types and representation cleanup](../../design/decisions/opaque-bridged-types-and-cleanup.md), [DEC-BRIDGE-007 compiler-owned bridge lifecycle interfaces](../../design/decisions/bridge-lifecycle-interfaces.md), [DEC-BRIDGE-008 nested bridge method declarations](../../design/decisions/nested-bridge-callable-declarations.md), [DEC-BRIDGE-009 explicit bridge-local semantic parameters](../../design/decisions/bridge-local-semantic-parameters.md), [DEC-BRIDGE-010 one bridged entity identity](../../design/decisions/bridged-object-identity-and-receivers.md), [DEC-BRIDGE-011 ordinary function bodies](../../design/decisions/ordinary-bridge-function-bodies.md), [DEC-BRIDGE-012 conversion coverage and ordinary shared types](../../design/decisions/dialect-difference-conversion-coverage.md), [PROP-ABI-001 provisional ABI interop architecture](../../design/proposals/abi-interop-architecture.md)

### OPEN-BRIDGE-002 — Cross-bridge lifetime, cleanup, failure, and resource transfer

- **Status:** Resolved
- **Applies to:** Bridge
- **Affected chapters:** SPEC-07, SPEC-08, SPEC-11
- **Owner:** Unassigned
- **Why resolved:** `DEC-BRIDGE-001` establishes paired, explicitly linked semantic and representation declarations, with ownership, lifetime, cleanup and resource checks illustrated in [SPEC-11](../11-representation-dialect-and-bridge.md#opaque-bridged-types-and-cleanup). `DEC-BRIDGE-004` establishes that logical mapping adds no failure, while operational materialization may return only errors explicitly declared by the semantic contract and cleans partial values through ordinary deterministic cleanup. `ForeignMemoryProvider.adopt`/`release` is now the accepted boundary for translating independently owned contiguous foreign memory into `MemoryRegion` and handing it back; it remains distinct from `MemoryProvider.claim`/`release`. One registered implementation may serve multiple simultaneously live regions, and all correlation with foreign handles or cleanup state is private implementation responsibility rather than language surface. No per-handle registration, general `Cleanup` interface, or new associated-type or `sealed` declaration form is introduced. `adopt` mirrors `MemoryProvider.claim`, replacing `MemoryRequest` with a `unique H`, where `H` implements non-generic `ForeignMemoryHandle`, and has fixed result `MemoryRegion | error<BadConversion>`. That interface declares inherited `uncopyable` plus ordinary methods for extent, alignment, initialized-prefix evidence, and consuming cleanup. It is directly lifetime-bearing: final unadopted authority automatically invokes cleanup. Initialization is `none` or a prefix length; arbitrary initial ranges may be represented conservatively as `none`. No separate `Storage` abstraction exists: each concrete handle is its provider-specific storage authority and provider-specific adoption performs conversion. Successful adoption is the provider's trusted assertion that foreign access ended; it transfers exclusive ownership into returned-region provenance while provider-private state retains only cleanup provenance. No universal readiness method or protocol state is added. Failed adoption invokes cleanup before returning `BadConversion`; final region cleanup dispatches matching provider `release`, which retrieves and cleans the handle. `release` receives no separate cleanup-state parameter, exposes no recoverable error, and crashes if cleanup cannot complete. Both methods are `BEYOND`. Extent and alignment use ordinary representation integers under contextual checks rather than public nominal evidence types, provisionally pending implementation experience. Outbound retained access requires unique backing-storage transfer into a concrete handle or a representation-owned copy held by it; retained shared borrowing is unavailable. Ordinary ownership flow declares that relationship without new syntax or metadata. `DEC-BRIDGE-005` resolves owner-dependent views by keeping them internal to specific semantic operations. `DEC-BRIDGE-006` establishes opaque semantic `bridge struct` declarations with explicit representation `implements bridge struct` definitions, representation-side construction, and final cleanup before backing destruction. `DEC-BRIDGE-007` requires exactly one compiler-owned lifecycle interface for bridged objects: CopyableBridge requires `copy` and `cleanup`, while Bridge requires inherited `uncopyable` and `cleanup`. Neither, both (including inherited conformance), or CopyableBridge combined with explicit or inherited uncopyable is a compile error. Cleanup has no result and may have an explicitly empty body; registration is not required. The lifecycle requirement applies to bridged types only. Preliminary `compiler interface` wording applies to both lifecycle contracts and `ForeignMemoryHandle`. Cleanup supplements ordinary destruction: the same hook runs for partial and complete objects, with all currently initialized fields alive for external-resource cleanup. Ordinary initialization checks govern field access; afterward the compiler cleans only the remaining initialized fields in reverse initialization order. The hook is not a manual normal-field destructor. Current lifecycle-interface names are `Bridge` and `CopyableBridge`, with later revision permitted. Required copy produces a fresh independent equivalent result and explicitly declares `Self | error<Allocation>` in every allocator context. The hook is compiler-only through ordinary `copy` syntax; explicit hook calls and callable-value extraction are compile errors. The hook uses ordinary error propagation; the `copy` operation exposes or excludes allocation failure according to the selected allocator's existing contract and established proofs. Lifecycle cleanup receives temporary mutable access through `mut this: Self`; the compiler retains teardown authority and completes field/storage destruction afterward. This does not alter ForeignMemoryHandle's consuming cleanup. The lifecycle, construction, copy, teardown, [handoff](../11-representation-dialect-and-bridge.md#temporary-access-and-owned-result-cases) and [failure](../11-representation-dialect-and-bridge.md#publication-outcomes-and-effects) cases cover the crossing rules on paper. The [paired struct grammar](../03-syntactic-grammar.md#bridge-contracts-and-implementations) separates exposed signatures from implementations and lifecycle hooks. DEC-BRIDGE-012 confirms reuse of ordinary callable contracts and no separate handoff syntax or ordinary programming semantics; only crossing-related permissions and checks are special. The copy receiver is `this: Self`, providing temporary const access without ownership transfer. Both lifecycle interface declarations and every compiler hook invocation have universal bare `BEYOND` contracts; concrete-effect narrowing is not selected. Bridge lifecycle cleanup is compiler-only; explicit source calls and callable-value extraction are compile errors. Ordinary release and separately declared early-close operations retain their established contracts. Unified partial/complete cleanup is confirmed, and cleanup crashes follow the existing deterministic unwinding rules. Provider lookup structures and indices are implementation details outside specification scope.
- **What it blocks:** Nothing.
- **Source references:** [architecture v5: Ownership across the bridge](../../archive/foundational_architecture_v5.md#ownership-across-the-bridge), [Failure semantics](../../archive/foundational_architecture_v5.md#failure-semantics)
- **Resolution or decision link:** [DEC-BRIDGE-001 paired bridge declarations](../../design/decisions/bridge-declaration-pairing.md), [DEC-BRIDGE-004 proof-only logical bridge mapping](../../design/decisions/proof-only-bridge-mapping.md), [DEC-BRIDGE-005 specific semantic operations and owned handoffs](../../design/decisions/semantic-operations-and-owned-handoffs.md), [DEC-PROTOCOL-002 foreign memory adoption protocol](../../design/decisions/foreign-memory-provider.md), [DEC-BRIDGE-006 opaque bridged types and representation cleanup](../../design/decisions/opaque-bridged-types-and-cleanup.md), [DEC-BRIDGE-007 compiler-owned bridge lifecycle interfaces](../../design/decisions/bridge-lifecycle-interfaces.md), [DEC-BRIDGE-008 nested bridge method declarations](../../design/decisions/nested-bridge-callable-declarations.md), [DEC-BRIDGE-009 explicit bridge-local semantic parameters](../../design/decisions/bridge-local-semantic-parameters.md), [DEC-BRIDGE-010 one bridged entity identity](../../design/decisions/bridged-object-identity-and-receivers.md), [DEC-BRIDGE-011 ordinary function bodies](../../design/decisions/ordinary-bridge-function-bodies.md), [DEC-BRIDGE-012 conversion coverage and ordinary shared types](../../design/decisions/dialect-difference-conversion-coverage.md), [PROP-ABI-001 provisional ABI interop architecture](../../design/proposals/abi-interop-architecture.md)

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

### OPEN-REPRESENTATION-009 — Native sub-byte bit-sequence storage

- **Status:** Deferred
- **Applies to:** Representation dialect
- **Affected chapters:** SPEC-05, SPEC-11
- **Owner:** Unassigned
- **Why unresolved:** A coherent future direction exists for a nonnumeric `bit[N]` sequence whose fields may share byte storage, use explicit unsigned-integer conversions, and expose bit-size/bit-offset inspection. Canonical bit order, materialized size, conversions, concurrency granularity, ABI mappings, and volatile/device/atomic behavior remain undecided. Backing integers or byte arrays plus operations satisfy current requirements, so implementation is not justified now.
- **What it blocks:** Native ergonomic declaration of independently named sub-byte fields only; it does not block fixed byte-addressed layout or generated backing-storage adapters.
- **Source references:** [SPEC-11 aggregate layout direction](../11-representation-dialect-and-bridge.md#aggregate-layout-direction)
- **Resolution or decision link:** [PROP-BIT-001 deferred bit-sequence proposal](../../design/proposals/bit-sequence-storage.md)

## Concurrency and resources

### OPEN-CONCURRENCY-001 — Concurrent failure semantics

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why resolved:** Recoverable failures remain ordinary task results and do not affect siblings. A task crash cleans locally, siblings continue to terminal states, and the enclosing crash occurs only after join. Lexical declaration and domain iteration order select the primary crash; other collected crashes are secondary diagnostics.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** [SPEC-10: Task failure, joining, and cleanup](../10-concurrency.md#task-failure-joining-and-cleanup)

### OPEN-CONCURRENCY-002 — Scope-exit cancellation

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why resolved:** Concurrent scopes are completion-driven, have no early-exit path, never implicitly cancel siblings, and cannot exit until every task has reached a terminal state and completed local cleanup. General cancellation remains outside the initial structured-concurrency contract.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** [SPEC-10: Task failure, joining, and cleanup](../10-concurrency.md#task-failure-joining-and-cleanup)

### OPEN-CONCURRENCY-003 — Task cleanup and ordering

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-08, SPEC-10
- **Owner:** Unassigned
- **Why resolved:** Task results remain pending until join and then commit deterministically in lexical/domain order. Any crash prevents all result commits and cleans pending results in reverse order. Task-local cleanup is reverse initialization order, may overlap across tasks, and participates in access/resource conflict checking.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** [SPEC-10: Task results](../10-concurrency.md#task-results), [SPEC-10: Task failure, joining, and cleanup](../10-concurrency.md#task-failure-joining-and-cleanup)

### OPEN-CONCURRENCY-004 — Nested synchronization and deadlock rules

- **Status:** Resolved
- **Applies to:** Common
- **Affected chapters:** SPEC-10
- **Owner:** Unassigned
- **Why resolved:** Distinct nested locks contribute program-wide compiler-inferred ordering constraints, and potential cycles are compile errors. Compiler-proved same-task reacquisition is a no-op; uncertain cases are rejected without runtime reentrancy. Nested task scopes are allowed but child tasks are distinct lock owners, so parent-lock/child-join cycles are rejected. Cleanup and release behavior is explicit.
- **What it blocks:** Nothing.
- **Source references:** [migration guide §6.10](../../migration_guide.md#610-concurrency)
- **Resolution or decision link:** [SPEC-10: Synchronization regions](../10-concurrency.md#synchronization-regions)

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
