# Language Specification Migration Guide

## 1. Purpose

This guide defines how the current syntax and foundational-architecture documents will become a coherent pre-implementation language specification.

The migration should preserve established intent, make conflicts visible, and expose missing rules without requiring every deferred feature to be designed immediately. The result should be precise enough to guide one compiler implementation. Supporting multiple independent compilers is not a primary goal.

The target specification covers:

- the common language core;
- the semantic dialect;
- the representation dialect;
- the explicit bridge between the dialects.

Compiler construction belongs in separate implementation documentation. The language specification defines required language behavior, not one compiler's internal data structures or optimization strategy.

## 2. Source documents and authority

The archived source documents remain the design basis until their content is migrated and reviewed.

### 2.1 Current sources

- `archive/syntax_v2.md` is authoritative for syntax and terminology.
- `archive/foundational_architecture_v5.md` is authoritative for architecture and semantics, subject to later decisions recorded in syntax v2.
- Syntax v2 may legitimately fill a semantic gap or settle an area previously deferred by architecture v5. Such content should be included rather than discarded merely because it appears in the syntax document.

Confirmed reconciliation rules include:

- use `MAPPING`, `WITHIN`, and `BEYOND` rather than `VALUE`, `LOCAL`, and `EXTERNAL`;
- retain anonymous callable literals as callable values, without implying general lambda syntax or implicit lexical capture;
- retain nominal named sums declared with `variant`; the concrete alternatives inside a sum remain types, not named variant fields or wrapper values;
- use comma-only temporary tuples as defined by syntax v2;
- include syntax-v2 decisions that settle previously deferred architecture areas.

### 2.2 Historical sources

Earlier versions may be consulted to understand rationale or evolution, but they are not authoritative. Migration should not combine old and new behavior merely because an older explanation is more detailed.

### 2.3 Conflict handling

Every conflict should be classified as one of:

1. **Terminology or spelling drift** — adopt syntax v2 terminology without changing the underlying semantic rule.
2. **Later clarification** — adopt syntax v2 and record that it clarifies architecture v5.
3. **Later semantic decision** — adopt syntax v2 and record the superseded architecture statement.
4. **Unresolved semantic conflict** — preserve both claims in the migration notes and request a decision before writing a normative rule.
5. **Example-only mismatch** — update the example to current syntax while preserving the architecture rule.

No conflict should be silently reconciled.

## 3. Documentation model

The language specification should be one logical reference work assembled from multiple Markdown chapters. Readers should have one canonical index and one set of authority rules, without requiring one very large source file.

Planned layout:

```text
docs/
  README.md
  migration_guide.md

  specification/
    README.md
    01-conformance-and-notation.md
    02-lexical-structure.md
    03-syntactic-grammar.md
    04-names-modules-and-programs.md
    05-types-and-static-semantics.md
    06-expressions-and-execution.md
    07-callables-effects-and-errors.md
    08-ownership-lifetimes-and-state.md
    09-generics-operations-and-units.md
    10-concurrency.md
    11-representation-dialect-and-bridge.md
    appendices/
      grammar-summary.md
      keywords-and-operators.md
      predefined-entities.md
      open-items.md

  design/
    README.md
    principles.md
    rationale/
    decisions/

  implementation/
    README.md
    compiler-architecture.md
    semantic-ir.md
    lowering-and-runtime.md
    validation-plan.md

  archive/
    README.md
    foundational_architecture_v1.md
    foundational_architecture_v2.md
    foundational_architecture_v3.md
    foundational_architecture_v4.md
    foundational_architecture_v5.md
    syntax_v1.md
    syntax_v2.md
```

Directories should be created when their first useful document is added. Each documentation directory should contain a `README.md` explaining its purpose, authority, and contents.

A separate proposals system is unnecessary initially. Existing language choices do not need retroactive proposals. Their rationale should be preserved in `design/principles.md` or focused rationale notes. Create a lightweight decision record only when:

- reconciliation requires a non-obvious choice;
- a decision supersedes an established rule;
- alternatives and consequences matter for later work;
- a choice creates a costly compatibility or implementation constraint.

Routine clarifications can be committed directly to the specification and summarized in its change log.

## 4. Specification status and scope

`specification/README.md` should define the authority and completeness of the reference. Each chapter should begin with a compact status block containing:

```text
Status: Draft | Reviewable | Implementable
Authority: Normative | Non-normative
Applies to: Common | Semantic dialect | Representation dialect | Bridge | Toolchain
Last reconciled from: source document and section
Open items: identifiers or None
```

The `Applies to` field is required because many rules are shared while representation rules differ deliberately. Prefer stating a common rule once, then adding explicit semantic-dialect and representation-dialect differences. Avoid duplicating the common rule in both dialect sections.

Status meanings:

- **Draft** — structure or substance remains unsettled; implementation must not assume completeness.
- **Reviewable** — intended behavior is present, but gaps or interactions may remain.
- **Implementable** — syntax, static semantics, dynamic semantics, and relevant diagnostics are defined well enough to implement and test.

These statuses describe specification readiness, not implementation progress.

## 5. Normative writing conventions

The maintained specification should distinguish:

- **normative rules** — required behavior;
- **examples** — illustrations that do not create rules;
- **rationale** — reasons and tradeoffs, kept outside normative text where practical;
- **implementation freedom** — behavior a compiler may choose without changing program semantics;
- **open or deferred behavior** — explicitly unavailable or unresolved behavior.

Each feature should define, where applicable:

1. terminology and concepts;
2. concrete grammar;
3. static semantics and validity constraints;
4. dynamic or execution semantics;
5. interaction with domains, ownership, state, errors, effects, and dialect boundaries;
6. required diagnostic condition, without prescribing exact diagnostic wording;
7. valid and invalid examples;
8. remaining open items.

Normative rules should eventually receive stable identifiers suitable for cross-references and conformance tests, for example `callable.mapping.totality` or `ownership.move.source-uninitialized`. Exact identifier names need not be frozen during initial migration.

## 6. Initial content mapping

The following mapping guides migration; it may be adjusted when a chapter becomes too broad or tightly coupled material needs to remain together.

### 6.1 Conformance and notation

Move or create:

- document authority and precedence;
- normative terminology;
- notation and grammar conventions;
- compiler freedom versus observable semantics;
- specification status and deferred-feature conventions;
- glossary of semantic identity, representation, guarantee, domain, ownership, access, state, and resource.

### 6.2 Lexical structure

Move and complete:

- comments;
- identifiers and enforced naming forms;
- keywords and reserved words;
- operators and punctuation;
- whitespace and line termination;
- numeric and string literals;
- source encoding and Unicode policy.

Known blockers include literal grammar, string escaping, statement termination, and nested-block-comment behavior.

### 6.3 Syntactic grammar

Move:

- declarations and bindings;
- callable and callable-literal forms;
- structs, interfaces, variants, arrays, enums, and temporary tuples;
- expressions and precedence;
- statements and refinement conditions;
- allocator contexts;
- concurrency forms;
- tests, guarantees, units, resources, modules, packages, projects, and entries.

Replace prose templates with a complete grammar. Resolve parsing ambiguities before marking this chapter implementable.

### 6.4 Names, modules, and programs

Move:

- visibility and mutation-authority visibility;
- scopes and name lookup;
- declarations and declaration order;
- module identity and `use` resolution;
- project-local module aliases;
- packages and transitive module closure;
- program entries and host-supplied entry environments;
- resource and error identity registration.

Publication, package management, and multi-compiler linkage can remain deferred unless required by the first compiler.

### 6.5 Types and static semantics

Move:

- fundamental and aggregate types;
- nominal identity;
- domains and refinement;
- arrays and symbolic dimensions;
- sums and named variants;
- interfaces and satisfaction;
- typestates and initialization states;
- errors and `none`;
- type compatibility and stronger-guarantee substitution;
- semantic versus representation type families.

Add precise rules for type identity, compatibility, checking, inference, and invalidation of refinements.

### 6.6 Expressions and execution

Move:

- operator behavior and precedence;
- invocation and member access;
- assignment, initialization, `:=`, and materialization;
- conversions;
- control flow and iteration;
- refinement-only `is` and `in` conditions;
- real-number precision boundaries;
- failure and return behavior.

Add evaluation order, temporary lifetime, cleanup on each exit path, and observable behavior at semantic materialization boundaries.

### 6.7 Callables, effects, and errors

Move:

- `MAPPING`, `WITHIN`, and `BEYOND` contracts;
- totality and crash restrictions;
- callable compatibility;
- higher-order callable values;
- noncapturing callable literals;
- external-resource refinement and inference;
- error domains, `try`, and `?!`.

Keep closures and implicit capture out of scope unless separately designed.

### 6.8 Ownership, lifetimes, and state

Move:

- `unique`, `shared`, and temporary access;
- const/default access and `mut` access;
- `move`, `copy`, `share`, and `release`;
- definite initialization;
- allocator contexts and lifetime regions;
- typestate transitions;
- refinement invalidation;
- deterministic cleanup.

Add escape rules, alias behavior, cleanup order, and the exact relationship between bindings, live values, ownership authority, and allocator-backed storage.

### 6.9 Generics, operations, and units

Move:

- explicit struct generics and inline callable-generic binding;
- bidirectional generic inference;
- interface and domain constraints;
- semantic `OPERATION`s and operator overloading;
- guarantees and laws;
- unit dimensions, conversions, and point/difference quantities.

The initial proof/guarantee mechanism must be sufficient for operations and unit conversions used by the first implementation. More general proof facilities may remain deferred.

### 6.10 Concurrency

Move:

- bounded `concurrent` scopes;
- task declarations and task domains;
- task results;
- ownership transfer into tasks;
- conflict checking;
- synchronization regions;
- lowering freedom.

Add failure, cancellation-by-scope-exit if any, cleanup, ordering, nested synchronization, and deadlock-related semantic rules. Detached tasks, general futures, and channels may remain deferred.

### 6.11 Representation dialect and bridge

Move:

- common-core relationship;
- representation-specific numeric and storage types;
- raw storage and initialization;
- pointers, addresses, layout, alignment, packing, and ABI concepts;
- low-level concurrency primitives;
- bridge value mapping and guarantee establishment;
- ownership, lifetime, cleanup, failure, and resource transfer;
- semantic-to-representation materialization;
- representation-to-semantic abstraction.

Both dialects and their boundary are in specification scope. Individual low-level mechanisms may remain incomplete, but their boundary assumptions and dependencies must be visible.

## 7. Migration phases

### Phase 0 — Preserve sources

Status: **Complete**.

- Move all existing versioned documents into `docs/archive/`.
- Add archive authority rules.
- Do not edit archived documents.

Completion condition: all source versions are preserved and discoverable.

### Phase 1 — Build indexes and registries

Status: **Complete**.

- Create `specification/README.md`, `design/README.md`, and `implementation/README.md`.
- Create terminology, conflict, deferred-item, and implementation-blocker registries.
- Give every open item a stable identifier, owner if useful, and affected chapter.

Completion condition: every source section has a target chapter and every known conflict has a disposition or open-item identifier.

### Phase 2 — Create chapter skeletons

Status: **Complete**.

- Add chapter purposes, scopes, dependencies, and planned subsections.
- Mark dialect applicability explicitly.
- Add cross-links before duplicating shared concepts.

Completion condition: the complete intended specification can be navigated even though sections remain incomplete.

### Phase 3 — Mechanical migration

Status: **Complete**.

- Move current rules and explanations into their target chapters.
- Update examples to syntax-v2 terminology.
- Preserve semantic meaning.
- Mark conflicting, missing, or provisional content instead of solving it silently.
- Record source provenance during migration.

Completion condition: all current authoritative content appears in the new structure and can be traced to its source.

### Phase 4 — Reconcile and normalize

Status: **Complete**. Chapters entered Phase 5 as Draft with explicit blockers.

- Resolve terminology drift.
- Apply confirmed later decisions from syntax v2.
- Remove duplicated normative rules by choosing one owning chapter and cross-linking from others.
- Separate normative behavior from rationale and implementation ideas.

Completion condition: every authoritative source unit is classified and normalized, semantic supersessions have decision records, and no unresolved `CONF-*` entry remains.

### Phase 5 — Close implementation blockers

Status: **Complete for the documented baseline**. The [chapter review](implementation/blockers.md#chapter-readiness-review) covers all eleven required chapters. The [grouped deferred review](implementation/worklist/deferred/README.md) follows under [DEC-SCOPE-001](design/decisions/first-compiler-scope.md).

- Complete lexical and syntactic grammars.
- Specify static and dynamic semantics.
- Define name resolution, type compatibility, inference, evaluation order, cleanup, and failure behavior.
- Decide which incomplete features are excluded from the first implementation rather than leaving partial behavior implied.

Completion condition: chapters required for the first compiler are marked implementable.

### Phase 6 — Validate the specification

- Add valid and invalid examples for each important rule.
- Check examples against the grammar and terminology registry.
- Turn examples into parser, semantic-analysis, and execution tests where practical.
- Review cross-feature interactions and both directions of the dialect bridge.

Completion condition: required behavior is testable and examples do not contradict normative rules.

### Phase 7 — Establish maintained authority

- Mark reviewed chapters authoritative in `specification/README.md`.
- Retain archived documents only as history.
- Remove temporary provenance notes when stable cross-references or history provide equivalent traceability.

Completion condition: readers no longer need the archived documents to determine current language behavior.

## 8. Open-item discipline

Deferred work is acceptable when its status and consequences are explicit. Each entry in `specification/appendices/open-items.md` should contain:

```text
ID:
Title:
Status: Open | Deferred | Excluded from first implementation | Resolved
Applies to:
Affected chapters:
Why unresolved:
What it blocks:
Resolution or decision link:
```

An item may remain deferred when no normative rule depends upon it. If another feature requires the missing behavior, either resolve it or narrow that feature's initial scope.

Known initial categories include:

- lexical and literal grammar;
- statement termination and parsing ambiguities;
- exact generic-inference algorithm;
- guarantee verification and trusted axioms;
- ownership escape and refinement invalidation;
- evaluation and cleanup order;
- module resolution, linkage, and build artifacts;
- representation vocabulary, ABI, and bridge mechanics;
- concurrency failure and synchronization details;
- package publication and version management;
- advanced metaprogramming and reflection.

## 9. Chapter completion checklist

A chapter is ready to be marked **Implementable** when:

- its authoritative terminology is consistent;
- its grammar is complete for included features;
- valid and invalid programs can be distinguished;
- static semantics are stated without relying on examples alone;
- observable runtime behavior is defined where relevant;
- implementation freedom is separated from required behavior;
- cross-chapter dependencies are linked;
- dialect applicability and differences are explicit;
- failure, cleanup, ownership, and refinement interactions are covered where relevant;
- open items are identified and do not silently block included behavior;
- representative positive and negative tests can be derived from the rules.

## 10. Versioning during migration

Maintained documents should use stable filenames rather than `_v1`, `_v2`, and similar suffixes. Version control, milestone tags, and change summaries should carry normal history once the documentation is placed in a repository.

Until version-control history is available, preserve milestone snapshots only in `archive/` and never overwrite a historical source. The archive is evidence of evolution, not a second maintained specification.
