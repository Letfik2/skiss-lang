# Specification Implementation Blockers

This registry is a view of unresolved specification work that prevents a chapter or capability from reaching **Implementable** status. Canonical descriptions and decisions live in the [open-item registry](../specification/appendices/open-items.md).

Severity relative to a first compiler remains provisional until [`OPEN-SCOPE-001`](../specification/appendices/open-items.md#open-scope-001--first-compiler-feature-baseline) is resolved.

## Classification

- **Foundational:** blocks broad compiler behavior or several chapters.
- **Chapter:** blocks one chapter from becoming Implementable.
- **Capability:** blocks only the named capability; it may be excluded once first-compiler scope is decided.

| ID | Class | Capability or chapter | Missing contract | Open items |
| --- | --- | --- | --- | --- |
| BLOCK-SCOPE-001 | Foundational | First-compiler conformance boundary | Included feature baseline | `OPEN-SCOPE-001` |
| BLOCK-LEXER-001 | Chapter | SPEC-02 lexical structure | Numeric and string literal grammar | `OPEN-LEX-001`, `OPEN-LEX-002` |
| BLOCK-LEXER-002 | Chapter | SPEC-02 lexical structure | Line termination and block-comment nesting | `OPEN-LEX-003`, `OPEN-LEX-004` |
| BLOCK-LEXER-003 | Chapter | SPEC-02 lexical structure | Source encoding and Unicode policy | `OPEN-LEX-005` |
| BLOCK-DIALECT-001 | Chapter | SPEC-02, SPEC-03, and SPEC-11 dialect selection | File classification, selection precedence, and mismatch diagnostics | `OPEN-DIALECT-001` |
| BLOCK-PARSER-001 | Foundational | SPEC-03 syntactic grammar | Complete unambiguous concrete grammar | `OPEN-PARSER-001`, `OPEN-PARSER-002` |
| BLOCK-NAMES-001 | Chapter | SPEC-04 names, modules, and programs | Declaration order and forward-reference rules | `OPEN-NAME-001` |
| BLOCK-MODULE-001 | Chapter | SPEC-04 names, modules, and programs | Name lookup and project/module resolution | `OPEN-MODULE-001` |
| BLOCK-LINKAGE-001 | Capability | Cross-module compilation | Linkage, separate compilation, and artifact contract | `OPEN-MODULE-002` |
| BLOCK-ENTRY-001 | Capability | Host program entry | CLI, OS, ABI, and host environment mapping | `OPEN-ENTRY-001` |
| BLOCK-TYPES-001 | Foundational | SPEC-05 types and static semantics | Complete type identity, compatibility, checking, and inference | `OPEN-TYPE-001`, `OPEN-TYPE-002` |
| BLOCK-CONVERSION-001 | Capability | Lossy semantic numeric conversion | Result, rounding/truncation, failure, and diagnostic policy | `OPEN-CONVERSION-001` |
| BLOCK-NUMERIC-001 | Chapter | SPEC-05 and SPEC-06 semantic reals | Finite range and exceptional-result behavior | `OPEN-NUMERIC-001` |
| BLOCK-GENERICS-001 | Chapter | SPEC-09 generics, operations, and units | Deterministic bidirectional generic inference | `OPEN-GENERIC-001` |
| BLOCK-GUARANTEE-001 | Capability | User-established guarantees | Mechanically checked proof mechanism | `OPEN-GUARANTEE-001` |
| BLOCK-GUARANTEE-002 | Capability | Trusted guarantees | `by axiom` trust and audit policy | `OPEN-GUARANTEE-002` |
| BLOCK-EXECUTION-001 | Foundational | SPEC-06 expressions and execution | Evaluation order and temporary lifetime | `OPEN-EXEC-001`, `OPEN-EXEC-002` |
| BLOCK-EXECUTION-002 | Foundational | SPEC-06 and SPEC-07 callable exits | Cleanup, failure, and return completion order | `OPEN-EXEC-003`, `OPEN-EXEC-004` |
| BLOCK-OWNERSHIP-001 | Foundational | SPEC-08 ownership, lifetimes, and state | Escape and alias rules | `OPEN-OWNERSHIP-001`, `OPEN-OWNERSHIP-002` |
| BLOCK-OWNERSHIP-002 | Foundational | SPEC-05 and SPEC-08 refinement | Refinement invalidation | `OPEN-OWNERSHIP-003` |
| BLOCK-OWNERSHIP-003 | Chapter | SPEC-08 ownership, lifetimes, and state | Exact binding/value/authority/storage model | `OPEN-OWNERSHIP-004` |
| BLOCK-ALLOCATOR-001 | Chapter | SPEC-08 allocator contexts | Construction, required operations, and failure contract | `OPEN-ALLOCATOR-001` |
| BLOCK-REPRESENTATION-001 | Capability | Representation raw storage | Bytes, encodings, pointers, and addresses | `OPEN-REPRESENTATION-001`, `OPEN-REPRESENTATION-002` |
| BLOCK-REPRESENTATION-002 | Capability | Representation layout and FFI | Alignment, packing, ABI, and calling conventions | `OPEN-REPRESENTATION-003`, `OPEN-REPRESENTATION-004` |
| BLOCK-BRIDGE-001 | Chapter | SPEC-11 dialect bridge | Value mapping and guarantee establishment | `OPEN-BRIDGE-001` |
| BLOCK-BRIDGE-002 | Chapter | SPEC-11 dialect bridge | Ownership, lifetime, cleanup, failure, and resource transfer | `OPEN-BRIDGE-002` |
| BLOCK-CONCURRENCY-001 | Chapter | SPEC-10 concurrency | Failure and scope-exit cancellation semantics | `OPEN-CONCURRENCY-001`, `OPEN-CONCURRENCY-002` |
| BLOCK-CONCURRENCY-002 | Chapter | SPEC-08 and SPEC-10 task lifetime | Task cleanup and ordering | `OPEN-CONCURRENCY-003` |
| BLOCK-CONCURRENCY-003 | Chapter | SPEC-10 synchronization | Nested synchronization and deadlock-related rules | `OPEN-CONCURRENCY-004` |
| BLOCK-REP-CONCURRENCY-001 | Capability | Representation concurrency | Concrete low-level primitives | `OPEN-REPRESENTATION-005` |
| BLOCK-REP-BITWISE-001 | Capability | Representation bitwise expressions | Operator tokens, precedence, associativity, and operand contracts | `OPEN-REPRESENTATION-006` |

## Deferred items that do not currently block documented initial behavior

`OPEN-MODULE-003`, `OPEN-PACKAGE-001`, `OPEN-GENERIC-002` through `OPEN-GENERIC-005`, `OPEN-STRING-001`, `OPEN-ENUM-001`, `OPEN-OPERATOR-001`, `OPEN-PREDEFINED-001`, `OPEN-STATE-001`, `OPEN-ALLOCATOR-002`, `OPEN-CONCURRENCY-005`, `OPEN-RESOURCE-001`, `OPEN-RESOURCE-002`, `OPEN-REPRESENTATION-007`, `OPEN-REPRESENTATION-008`, and `OPEN-META-001` through `OPEN-META-002` remain deferred. Their status must be reconsidered after first-compiler scope is decided.
