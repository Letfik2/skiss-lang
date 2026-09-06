# Conformance and Notation

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Semantic dialect, Representation dialect, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`

Phase 4 reconciled authority, status, and documentation rules. Chapters remain Draft while their explicit Phase 5 blockers remain open.

## Purpose

Establish specification authority, conformance vocabulary, notation, and shared concepts used by every later chapter.

## Authority and precedence

<a id="migrated-src-guide-authority-001"></a>
Until a Draft topic is reviewed and explicitly promoted, authority remains with:

1. `syntax_v2.md` for syntax and terminology;
2. `foundational_architecture_v5.md` for architecture and semantics, subject to later decisions recorded in syntax v2;
3. `migration_guide.md` for migration and reconciliation procedure.

Earlier versions are historical evidence only. They cannot establish current behavior.

Conflicts are classified as terminology or spelling drift, later clarification, later semantic decision, unresolved semantic conflict, or example-only mismatch. Unresolved semantic conflicts must be registered before a normative rule is written. No conflict may be silently reconciled.

Phase 4 used evidence-based precedence: syntax v2 controls syntax and terminology, while its semantic content controls only where it clearly records a later decision or fills an architecture-v5 gap. A genuine semantic contradiction requires an explicit decision before reconciliation can complete. Semantic supersessions are recorded under [`design/decisions/`](../design/decisions/); unresolved conflicts alone belong in the [conflict registry](../design/conflicts.md).

<a id="migrated-src-syn-preamble-001"></a>
Syntax v2 establishes source syntax and terminology. Architectural meaning comes from architecture source except where syntax v2 deliberately fills a gap or records a later decision.

<a id="migrated-src-arch-preamble-001"></a>
Architecture v5 establishes foundational semantics and architectural goals. Syntax shown there is illustrative and yields to syntax v2.

## Normative and non-normative material

<a id="migrated-src-guide-normative-001"></a>
Normative rules define required language behavior. Examples illustrate rules but do not create them. Rationale records reasons and tradeoffs. Implementation freedom identifies choices a compiler may make without changing observable behavior. Open or deferred behavior is unavailable or unresolved and must be named explicitly.

Where applicable, a feature definition covers terminology, concrete syntax, static validity, execution behavior, cross-feature interactions, required diagnostic conditions, valid and invalid examples, and remaining open items. Exact diagnostic wording is implementation-defined unless separately required.

Normative rule identifiers may be introduced when rules stabilize. Phase 4 reconciliation does not freeze those identifiers.

## Conformance

A conforming implementation must accept programs admitted by implementable normative rules, reject invalid programs where a diagnostic is required, and preserve specified observable behavior. It may choose internal data structures, lowering, optimization, and physical representation wherever those choices are declared implementation freedom.

A Draft chapter is not a complete conformance contract. Missing behavior must not be inferred from examples, implementation convenience, or historical sources.

## Dialect applicability

Rules marked **Common** apply to both language dialects. Rules may instead apply specifically to **Semantic dialect**, **Representation dialect**, explicit **Bridge**, or **Toolchain**.

Common behavior should have one owning rule. Dialect-specific differences add to or constrain that rule rather than duplicating it. Representation details do not cross into semantic behavior unless explicit bridge establishes them.

## Grammar and notation

Chapter 2 owns lexical tokens. Chapter 3 owns token composition and consolidated grammar. Feature chapters own static and dynamic meaning. Reconciled grammar fragments preserve established source forms but do not imply complete or unambiguous grammar.

Code blocks and schematic forms are examples unless surrounding text explicitly states a rule. Bracket, angle-bracket, domain, state, array, and unit syntax shown inside language forms must not be mistaken for specification-metalanguage optionality.

## Specification status

<a id="migrated-src-guide-status-001"></a>
- **Draft:** structure or substance remains unsettled; implementation must not assume completeness.
- **Reviewable:** intended behavior is present, but gaps or interactions may remain.
- **Implementable:** included syntax, static semantics, dynamic semantics, and relevant diagnostics are defined well enough to implement and test.

Status describes specification readiness, not compiler progress. Each chapter states authority, applicability, last reconciliation source, and open items.

Related open item: [`OPEN-SCOPE-001`](appendices/open-items.md#open-scope-001--first-compiler-feature-baseline).

## Open and deferred behavior

<a id="migrated-src-guide-open-items-001"></a>
Every unresolved item has stable ID, status, applicability, affected chapters, reason, blocking effect, and resolution link. An item may remain deferred only when no normative included behavior depends on it. Otherwise, it must be resolved or dependent feature must be narrowed or excluded.

Open items live in [open-item registry](appendices/open-items.md). Unresolved source conflicts live in [conflict registry](../design/conflicts.md). Implementation blockers are a derived view and do not replace either registry.

## Chapter readiness

<a id="migrated-src-guide-completion-001"></a>
A chapter can become Implementable only when terminology is consistent; included grammar is complete; valid and invalid programs are distinguishable; static and observable runtime semantics are stated; implementation freedom is separated; dependencies and dialect differences are linked; relevant failure, cleanup, ownership, and refinement behavior is covered; and representative positive and negative tests can be derived.

Phase 4 reconciliation alone does not satisfy those completeness claims.

## Core terminology

Canonical migration terms are indexed in [terminology registry](appendices/terminology.md). Later chapters own their normative definitions. Core terms include semantic identity, representation, guarantee, domain, ownership, access, state refinement, resource, semantic dialect, representation dialect, and bridge.

## Migration state

All migration-guide and source-preamble rows owned by this chapter are reconciled and linked from [source map](appendices/source-map.md). Chapter remains **Draft** pending first-compiler scope and later implementation-blocker decisions.
