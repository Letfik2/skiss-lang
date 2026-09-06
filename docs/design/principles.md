# Language Design Principles

> Status: Draft<br>
> Authority: Non-normative<br>
> Last reconciled from: foundational architecture v5 — phase 4 reconciliation complete; see source map<br>

This document contains reconciled non-normative rationale. Normative behavior is owned by the linked specification chapters.

## Purpose

Explain project values and tradeoffs that motivate specification rules. Normative behavior remains owned by the [language specification](../specification/README.md).

<a id="migrated-src-arch-north-stars-001"></a>
## North stars

1. Help the compiler help you.
2. Genuinely separate concepts should be simple, powerful, and reusable.
3. Express meaning; lower representation.

<a id="migrated-src-arch-help-compiler-001"></a>
## Help the compiler help you

The language should encourage programmers to express useful semantic information explicitly so the compiler can improve correctness, testing, optimization, and understanding.

<a id="migrated-src-arch-simple-concepts-001"></a>
## Genuinely separate concepts should be simple, powerful, and reusable

Prefer a small number of orthogonal semantic mechanisms that combine broadly, over many specialized constructs solving variations of the same problem.

<a id="migrated-src-arch-lower-representation-001"></a>
## Express meaning; lower representation

Semantic source code should primarily specify semantic requirements and guarantees, while physical representation and implementation are left to lowering. When physical representation is itself part of the required contract, that work belongs explicitly in the representation dialect rather than being mixed into ordinary semantic source.

---

<a id="migrated-src-arch-core-principles-001"></a>
## Core principles

1. Semantic guarantees are part of types.
2. Guarantees must be established, and established guarantees may be exploited.
3. Stronger guarantees satisfy weaker requirements.
4. Representation is separate from semantic meaning unless explicitly selected through the representation dialect.
5. State, ownership, and resource dependencies are explicit.
6. The same semantic rules apply uniformly to values.
7. Preserve and reuse semantic information rather than hiding or duplicating it.

<a id="migrated-src-arch-guarantees-types-001"></a>
## Semantic guarantees are part of types

Types describe established semantic facts about values and computations, including domains, callable behavior, ownership, lifetime, and other meaningful constraints. Value domains constrain what a value may be, while callable kinds constrain what a computation may observe or affect.

<a id="migrated-src-arch-guarantees-established-001"></a>
## Guarantees must be established, and established guarantees may be exploited

A stronger guarantee cannot be assumed without proof, checking, or explicit assertion; once established, it may be relied upon by the programmer, type system, compiler, and tooling. In some cases, guarantees are assumed through an explicit trusted `by axiom` boundary.

<a id="migrated-src-arch-stronger-guarantees-001"></a>
## Stronger guarantees satisfy weaker requirements

Narrower domains, stronger callable kinds, stronger ownership guarantees, and similar semantic promises may substitute for weaker requirements where doing so is sound.

<a id="migrated-src-arch-representation-separation-001"></a>
## Representation is separate from semantic meaning unless explicitly selected through the representation dialect

Within the semantic dialect, storage location, allocator, physical representation, address, packing, and similar implementation choices are not source-level semantic properties. If exact physical representation is itself part of the required contract, the code belongs in the representation dialect and crosses into semantic code only through the explicit bridge between the dialects.

<a id="migrated-src-arch-explicit-state-001"></a>
## State, ownership, and resource dependencies are explicit

Ownership, access, sharing, lifetime, and cleanup are semantic properties where the program owns a value or resource. Owned resources have deterministic lifetime and cleanup. Ambient external resources such as a filesystem, clock, or network are not implied to be owned by the program; instead their dependencies are made explicit through `BEYOND` resource refinement. Observable mutation depends upon the authorities and external dependencies that can observe or affect the state.

<a id="migrated-src-arch-uniform-values-001"></a>
## The same semantic rules apply uniformly to values

Executable values, aggregates, and other semantic values obey the same domain, ownership, lifetime, and state rules as ordinary data rather than introducing privileged exceptions.

<a id="migrated-src-arch-reuse-information-001"></a>
## Preserve and reuse semantic information rather than hiding or duplicating it

When an existing semantic mechanism can express something cleanly, reuse it; avoid wrappers, erasure, and parallel mechanisms that discard information.

---

<a id="migrated-src-arch-pillars-001"></a>
## Three Foundational Pillars

The language is built around three closely integrated semantic systems. Each makes programmer intent explicit in a form the compiler can understand, verify where possible, and rely upon for optimization, testing, and static reasoning. They are not intended as independent annotation systems, but as dimensions of a common semantic type model.

1. Typed callables
2. First-class value domains
3. Deterministic ownership, memory, and lifetimes

<a id="migrated-src-arch-typed-callables-001"></a>
## Typed Callables

Callables have distinct semantic kinds that describe what information and state their execution may depend upon or affect. These kinds are part of the callable's type rather than annotations applied to a generic function type.

The initial kinds are:
- MAPPING: A total, deterministic transformation of explicit input values into output values. It has no externally observable effects or ambient dependencies and always produces a valid result for inputs within its declared domains. Internal allocation and mutation are permitted when they cannot be observed outside the computation.
- WITHIN: May observe or modify state explicitly provided to the computation, while remaining independent of ambient or otherwise hidden state. Ownership and access properties of its inputs define what state may be read, mutated, consumed, or retained.
- BEYOND: May observe or affect state or resources beyond its explicit inputs. External dependencies should be refinable where useful—for example filesystem, clock, randomness, network, or other global resources—to improve optimization, testing, and understanding.

These are genuinely different callable types. A stronger callable may satisfy a requirement for a weaker one where substitution is sound, but the distinction remains part of its type.

Callable kind answers what state and effects an invocation may depend upon or affect. Additional established properties such as invertibility, monotonicity, or algebraic laws are orthogonal guarantees rather than additional callable kinds. A `MAPPING` may therefore carry many guarantees stronger or more specific than the baseline `MAPPING` contract without creating a fourth rung in the `MAPPING` / `WITHIN` / `BEYOND` hierarchy.

The callable system is intended to give the compiler meaningful freedom. In particular, MAPPING is deliberately stronger than conventional notions of a pure function: its guarantees permit aggressive elimination, reuse, movement, speculation, constant evaluation, and related optimizations.

Physical storage identity is not part of a semantic-dialect value's meaning. Two semantically identical values may differ in:
- address;
- allocator;
- stack versus heap placement;
- packed representation;
- temporary storage;
- physical object arrangement.
An allocator used to construct a returned value can potentially be regarded as placement context, rather than a hidden semantic input. Exact representation/storage identity is not exposed by semantic-dialect types; when representation itself must become part of the source-level contract, that code belongs in the representation dialect.

<a id="migrated-src-arch-value-domains-001"></a>
## First-Class Value Domains

A value's type may include a compiler-understood domain describing which values it is permitted to contain.

Examples might include:
- percentage: real<6> \[0, 1\]
- distance: real<8> \[>= 0\]
- divisor: real<8> \[!= 0\]
- index: int \[0, N)

Domains are part of the semantic type of a value rather than documentation or detached preconditions. They may apply to variables, parameters, fields, return values, symbolic structural values, and other typed values.

The initial domain system should remain deliberately restricted to relationships the compiler can understand and reason about reliably. This can include simple ranges and exclusions as well as useful symbolic relationships between values. Arbitrary user-defined predicates need not be supported.

A stronger, narrower domain may satisfy a requirement for a weaker, wider domain where sound. Transitioning in the opposite direction—from an unknown or wider domain into a narrower one—requires the guarantee to be established explicitly through static proof, a runtime check, or an explicit programmer assertion. It is a compile-time error to rely on a domain that has not been established.

Once established, domain information is trusted and propagated by the compiler. This enables range analysis, branch and bounds-check elimination, validation of total MAPPING functions, better test generation and boundary testing, and clearer expression of programmer intent.

Domains may also provide the constraint machinery for later structural types, such as symbolic array lengths and related dimensions, without requiring a separate general-purpose theorem system.

Domains use standard mathematical open and closed interval notation.

<a id="migrated-src-arch-deterministic-ownership-001"></a>
## Deterministic Ownership, Memory, and Lifetimes

Ownership, sharing, mutation, storage lifetime, and resource cleanup are explicit semantic properties of values rather than primarily runtime conventions.

Values are uniquely owned by default, ownership is represented in the type system, sharing is explicit, and resources are cleaned up deterministically when their owning lifetime ends. Static ownership and lifetime reasoning is preferred, while more dynamic mechanisms may be used where static tracking is insufficient.

Memory semantics interact directly with callable semantics rather than being imposed identically on every callable kind.

A MAPPING computation may internally allocate, mutate, move, and reuse storage so long as those implementation choices are not observably part of the value's semantics. In particular, uniquely owned input may be consumed and destructively transformed while still presenting a pure value transformation to the caller.

A WITHIN computation may operate directly on caller-visible state when that state is explicitly represented through its inputs and their ownership/access contracts.

An BEYOND computation may additionally interact with ambient resources or state, subject to whatever external-resource contracts are declared.

Storage identity and semantic identity are separate in the semantic dialect. The allocator, address, region, or physical storage used for a semantic value does not alter its meaning. When physical storage or representation must itself be contractual, that code is expressed in the representation dialect. This permits different callable kinds to interact differently with allocator contexts while preserving a common underlying ownership and lifetime system across both dialects.

Deterministic lifetime information also gives the compiler strong knowledge about aliasing, object validity, escape, reusable storage, stack or arena promotion, allocation coalescing, and destruction. Together with callable kinds and value domains, this allows implementations to use destructive and low-level optimizations without weakening the higher-level semantic guarantees seen by the programmer.

---

## Migration state

All source-map rows assigned to design principles are reconciled as non-normative rationale. Normative requirements remain in their owning specification chapters.
