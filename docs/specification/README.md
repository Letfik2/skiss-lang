# Language Specification

This directory is the canonical home of the maintained skiss language specification. The [Phase 5 review](../implementation/blockers.md#chapter-readiness-review) covers the included baseline in all eleven chapters. Deferred features remain outside that baseline.

## Authority during migration

Until a Draft topic is reviewed and explicitly promoted here, authority remains with:

1. [`syntax_v2.md`](../archive/syntax_v2.md) for syntax and terminology;
2. [`foundational_architecture_v5.md`](../archive/foundational_architecture_v5.md) for architecture and semantics, subject to later decisions in syntax v2;
3. [`migration_guide.md`](../migration_guide.md) for reconciliation and migration process.

A chapter becomes authoritative only for topics that its status block marks as reviewed. Phase 4 reconciliation does not promote Draft chapters or supersede archived source authority. Historical source versions remain non-authoritative context.

## Chapters

| Chapter | Status | Applies to |
| --- | --- | --- |
| [1. Conformance and Notation](01-conformance-and-notation.md) | Implementable | Common, Semantic dialect, Representation dialect, Bridge, Toolchain |
| [2. Lexical Structure](02-lexical-structure.md) | Implementable | Common, Representation dialect |
| [3. Syntactic Grammar](03-syntactic-grammar.md) | Implementable | Common, Semantic dialect, Representation dialect, Bridge, Toolchain |
| [4. Names, Modules, and Programs](04-names-modules-and-programs.md) | Implementable | Common, Bridge, Toolchain |
| [5. Types and Static Semantics](05-types-and-static-semantics.md) | Implementable | Common, Semantic dialect, Representation dialect |
| [6. Expressions and Execution](06-expressions-and-execution.md) | Implementable | Common, Semantic dialect |
| [7. Callables, Effects, and Errors](07-callables-effects-and-errors.md) | Implementable | Common, Bridge |
| [8. Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) | Implementable | Common, Bridge |
| [9. Generics, Operations, and Units](09-generics-operations-and-units.md) | Implementable | Common, Toolchain |
| [10. Concurrency](10-concurrency.md) | Implementable | Common, Toolchain |
| [11. Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) | Implementable | Common, Semantic dialect, Representation dialect, Bridge, Toolchain |

Read chapters in numeric order for their primary dependency flow. Each chapter also links directly to other owning chapters where cross-feature behavior will be defined.

## Normative ownership

| Concept | Owning chapter |
| --- | --- |
| Types and type compatibility | [5. Types and Static Semantics](05-types-and-static-semantics.md) |
| Callable kinds and compatibility | [7. Callables, Effects, and Errors](07-callables-effects-and-errors.md) |
| Ownership, lifetime, access, and cleanup | [8. Ownership, Lifetimes, and State](08-ownership-lifetimes-and-state.md) |
| External resources | [7. Callables, Effects, and Errors](07-callables-effects-and-errors.md) |
| Structured concurrency | [10. Concurrency](10-concurrency.md) |
| Dialect and bridge behavior | [11. Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) |

Other chapters may include explicitly non-normative summaries and direct links to these owners.

## Chapter status contract

Every chapter must begin with:

```text
Status: Draft | Reviewable | Implementable
Authority: Normative | Non-normative
Applies to: Common | Semantic dialect | Representation dialect | Bridge | Toolchain
Last reconciled from: source document and section
Open items: identifiers or None
```

- **Draft:** structure or substance remains unsettled.
- **Reviewable:** intended behavior is present, but gaps or interactions may remain.
- **Implementable:** included syntax, static semantics, dynamic semantics, and diagnostics are sufficient to implement and test.

Status describes specification readiness, not compiler progress.

## Migration registries

- [`Source map`](appendices/source-map.md) — complete source-unit coverage, reconciliation status, exact primary destinations, decisions, and secondary indexes.
- [`Terminology`](appendices/terminology.md) — canonical vocabulary and historical spellings.
- [`Open items`](appendices/open-items.md) — unresolved, deferred, excluded, and resolved specification work.
- [`Design conflicts`](../design/conflicts.md) — unresolved semantic conflicts only.
- [`Reconciliation decisions`](../design/decisions/README.md) — accepted semantic supersessions from Phase 4.
- [`Implementation blockers`](../implementation/blockers.md) — views of open items that prevent specified readiness.

Secondary destinations must cross-reference the one owning destination recorded in the source map. They must not duplicate normative rules.

## Reference appendices

- [`Grammar Summary`](appendices/grammar-summary.md) — derived consolidated grammar index; chapter 3 remains canonical.
- [`Keywords and Operators`](appendices/keywords-and-operators.md) — derived token and operator index.
- [`Predefined Entities`](appendices/predefined-entities.md) — derived index of language and host-provided entities.

These Draft appendices derive only from reconciled owning chapters and create no independent normative rules.
