# Terminology Registry

This derived registry records canonical specification vocabulary and historical source spellings. Definitions summarize owning chapters for indexing; they are not independent normative rules.

## Fields

- **ID:** stable topic identifier.
- **Canonical term:** spelling used by maintained documentation.
- **Meaning:** migration-level summary of established intent.
- **Historical/source spelling:** spelling replaced during normalization or retained only as cited evidence.
- **Applies to:** dialect or boundary.
- **Owner:** planned specification chapter.
- **Evidence:** authoritative source section or confirmed reconciliation rule.

## Terms

| ID | Canonical term | Meaning | Historical/source spelling | Applies to | Owner | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| TERM-CALLABLE-001 | `MAPPING` | Total deterministic callable over explicit inputs, without observable ambient effects. | `VALUE` | Common | SPEC-07 | [Migration guide §2.1](../../migration_guide.md#21-current-sources), [syntax v2: Callables](../../archive/syntax_v2.md#callables) |
| TERM-CALLABLE-002 | `WITHIN` | Callable that may observe or modify explicitly supplied caller state without ambient dependencies. | `LOCAL` | Common | SPEC-07 | [Migration guide §2.1](../../migration_guide.md#21-current-sources), [syntax v2: Callables](../../archive/syntax_v2.md#callables) |
| TERM-CALLABLE-003 | `BEYOND` | Callable that may observe or affect resources beyond explicit inputs; a bare foreign `BEYOND` conservatively overlaps every external resource, while `BEYOND<...>` supplies a trusted narrower bound. | `EXTERNAL` | Common | SPEC-07 | [Migration guide §2.1](../../migration_guide.md#21-current-sources), [syntax v2: Callables](../../archive/syntax_v2.md#callables) |
| TERM-CALLABLE-004 | callable literal | Anonymous, explicitly typed callable value without implicit lexical capture. | anonymous lambda | Common | SPEC-07 | [Migration guide §2.1](../../migration_guide.md#21-current-sources), [syntax v2: Callables](../../archive/syntax_v2.md#callables) |
| TERM-TYPE-001 | `str` | Fundamental semantic string type with canonical Unicode semantics. | `string` | Common | SPEC-05 | [syntax v2: Foundational keywords](../../archive/syntax_v2.md#foundational-keywords), [architecture v5: Strings](../../archive/foundational_architecture_v5.md#strings) |
| TERM-ACCESS-001 | `mut` | Source qualifier granting mutable access where otherwise permitted. | `mutable` | Common | SPEC-08 | [syntax v2: Ownership, access, rebindability](../../archive/syntax_v2.md#ownership-access-rebindability) |
| TERM-ACCESS-002 | const access | Default access mode permitting observation but not semantic mutation through that access path. | explicit `const` spelling in architecture examples | Common | SPEC-08 | [syntax v2: Ownership, access, rebindability](../../archive/syntax_v2.md#ownership-access-rebindability), [architecture v5: Access state](../../archive/foundational_architecture_v5.md#access-state) |
| TERM-FAILURE-001 | `crash` | Unrecoverable failure operation; `assert` condition failure produces it. | `panic` | Common | SPEC-07 | [syntax v2: Unrecoverable failure](../../archive/syntax_v2.md#unrecoverable-failure), [architecture v5: Panic and assertions](../../archive/foundational_architecture_v5.md#panic-and-assertions) |
| TERM-SUM-001 | `variant` | Nominal named closed sum whose alternatives remain concrete types; repeated alternatives are invalid in every sum form. | named sum | Common | SPEC-05 | [Owning rule](../05-types-and-static-semantics.md#migrated-src-syn-sum-001), [decision `DEC-SUM-001`](../../design/decisions/repeated-sum-alternatives.md) |
| TERM-OPERATION-001 | `OPERATION` | Expression-level semantic transformation with `MAPPING`-level requirements and no inherent callable materialization boundary. | provisional semantic operation | Common | SPEC-09 | [syntax v2: Declared OPERATIONs](../../archive/syntax_v2.md#declared-operations), [architecture v5: Semantic Operations](../../archive/foundational_architecture_v5.md#semantic-operations-operators-and-general-guarantees) |
| TERM-DOMAIN-001 | domain | Compiler-understood set of valid values carried as semantic type information. | range, constraint | Common | SPEC-05 | [syntax v2: Domains](../../archive/syntax_v2.md#domains), [architecture v5: First-Class Value Domains](../../archive/foundational_architecture_v5.md#first-class-value-domains) |
| TERM-DOMAIN-002 | infinity bound | `inf`, `+inf`, or `-inf` used only as an unbounded domain endpoint, never as a semantic numeric value. | semantic infinity value | Common | SPEC-05 | [Owning rule](../05-types-and-static-semantics.md#migrated-src-syn-domains-001), [decision `DEC-NUMERIC-001`](../../design/decisions/bounds-only-infinity.md) |
| TERM-UNIT-001 | unit | Static description of how a numeric quantity of a dimension is expressed; source qualification uses `u[...]`. | `unit m` examples | Common | SPEC-09 | [syntax v2: Units](../../archive/syntax_v2.md#units-and-unit-conversions), [architecture v5: Units](../../archive/foundational_architecture_v5.md#units-and-dimensional-analysis) |
| TERM-TUPLE-001 | temporary tuple | Non-first-class, unnamed compiler-managed transport from a callable's multiple result components to matching return and destination lists; persistent or compositional use requires an explicit struct. | parenthesized anonymous struct | Common | SPEC-05 | [Migration guide §2.1](../../migration_guide.md#21-current-sources), [syntax v2: Tuples](../../archive/syntax_v2.md#tuples) |
| TERM-SEMANTICS-001 | semantic identity | Observable meaning that determines when values are semantically the same, independent of unconstrained storage choices. | value identity | Semantic dialect | SPEC-01 | [architecture v5: Core principles](../../archive/foundational_architecture_v5.md#core-principles) |
| TERM-REPRESENTATION-001 | representation | Physical width, encoding, layout, address, ABI, and related storage properties exposed only when selected through representation semantics. | low-level representation | Representation dialect | SPEC-11 | [architecture v5: Low-Level / Representation Layer](../../archive/foundational_architecture_v5.md#low-level--representation-layer) |
| TERM-GUARANTEE-001 | guarantee | Compiler-understood semantic fact established by compiler reasoning, derivation, proof, or explicit trusted `by axiom` before exploitation. | law, algebraic guarantee | Common | SPEC-09 | [Owning rule](../09-generics-operations-and-units.md#migrated-src-syn-guarantee-001), [decision `DEC-GUARANTEE-001`](../../design/decisions/trusted-axioms.md) |
| TERM-OWNERSHIP-001 | ownership | Persistent authority responsible for a value's lifetime and deterministic cleanup; unique by default and shared explicitly. | memory ownership | Common | SPEC-08 | [architecture v5: Ownership state](../../archive/foundational_architecture_v5.md#ownership-state) |
| TERM-STATE-001 | state refinement | Flow-sensitive narrowing of established value state, including sum alternative, domain, initialization, ownership, and typestate. | typestate refinement | Common | SPEC-08 | [architecture v5: State refinement](../../archive/foundational_architecture_v5.md#state-refinement) |
| TERM-RESOURCE-001 | resource | Compiler-known identity describing possible ambient effects of `BEYOND` callables; compositions are positive and transitive. | external resource domain | Common | SPEC-07 | [syntax v2: Resources](../../archive/syntax_v2.md#resources), [architecture v5: External Resource Refinement](../../archive/foundational_architecture_v5.md#external-resource-refinement) |
| TERM-DIALECT-001 | semantic dialect | Source dialect where physical representation remains primarily compiler-controlled. | semantic-first dialect | Semantic dialect | SPEC-11 | [architecture v5: Low-Level / Representation Layer](../../archive/foundational_architecture_v5.md#low-level--representation-layer) |
| TERM-DIALECT-002 | representation dialect | Source dialect where physical representation may be part of programmer-visible contract. | representation-first dialect, low-level layer | Representation dialect | SPEC-11 | [architecture v5: Low-Level / Representation Layer](../../archive/foundational_architecture_v5.md#low-level--representation-layer) |
| TERM-BRIDGE-001 | bridge | Explicit boundary that maps values and establishes guarantees between semantic and representation dialects. | semantic/representation boundary | Bridge | SPEC-11 | [architecture v5: Semantic/representation bridge](../../archive/foundational_architecture_v5.md#semanticrepresentation-bridge) |
| TERM-MODULE-001 | module | Semantic namespace identified by its per-file declaration plus containing source directory; matching declarations in one directory merge. | implementation group | Common | SPEC-04 | [Owning rule](../04-names-modules-and-programs.md#migrated-src-syn-module-001) |
| TERM-PACKAGE-001 | package | Build root selecting semantic modules and their transitive `use` closure. | artifact/build unit | Toolchain | SPEC-04 | [syntax v2: Projects, Packages, and Modules](../../archive/syntax_v2.md#projects-packages-and-modules) |
| TERM-PROJECT-001 | project | Development and build environment binding project-local module names to declared modules and source locations. | project environment | Toolchain | SPEC-04 | [syntax v2: Projects, Packages, and Modules](../../archive/syntax_v2.md#projects-packages-and-modules) |
| TERM-NONE-001 | `none` | Singleton type whose sole value is `none`. | null-like absence | Common | SPEC-05 | [Owning rule](../05-types-and-static-semantics.md#migrated-src-arch-none-001) |
| TERM-REPRESENTATION-002 | portable numeric widths | Required representation types `i8/i16/i32/i64`, `u8/u16/u32/u64`, and `f16/f32/f64`. | open-ended `iN/uN/fN` families | Representation dialect | SPEC-11 | [Owning rule](../11-representation-dialect-and-bridge.md#migrated-src-arch-type-distinction-001) |
| TERM-PROTOCOL-001 | `protocol` | Inspectable compiler-owned nominal contract with privileged semantics, protocol-specific verification, and mandatory registration before protocol operations are used. | special compiler-owned interface | Common / Toolchain | SPEC-05 | [Owning rule](../05-types-and-static-semantics.md#compiler-owned-protocols), [decision `DEC-PROTOCOL-001`](../../design/decisions/protocol-registration.md) |
| TERM-REGISTRATION-001 | `register` | Declaration that names an explicit protocol type and transfers a conforming implementation instance into the compiler-owned registry for a statically tracked lifetime. | `allocator` declaration, `memory_provider` declaration | Common / Toolchain | SPEC-05 | [Owning rule](../05-types-and-static-semantics.md#compiler-owned-protocols), [decision `DEC-PROTOCOL-001`](../../design/decisions/protocol-registration.md) |
| TERM-ABI-001 | foreign C environment | Header-derived C types, symbols, constants, and temporary values available only to an inspectable adapter inside one `foreign C` block. The profile name supplies `C::name` and `C::(...)` qualification; no contained C entity may enter an exported Skiss signature or escape into ordinary Skiss code. | globally visible C ABI type or pointer carrier | Representation / Bridge | SPEC-11 | [Owning rule](../11-representation-dialect-and-bridge.md#sealed-abi-carriers-and-semantic-memory-access), [decision `DEC-ABI-001`](../../design/decisions/c-abi-foreign-bindings.md) |

## Historical source files

Earlier source versions are indexed only at file level:

- [`syntax_v1.md`](../../archive/syntax_v1.md)
- [`foundational_architecture_v1.md`](../../archive/foundational_architecture_v1.md)
- [`foundational_architecture_v2.md`](../../archive/foundational_architecture_v2.md)
- [`foundational_architecture_v3.md`](../../archive/foundational_architecture_v3.md)
- [`foundational_architecture_v4.md`](../../archive/foundational_architecture_v4.md)

They may explain evolution but cannot establish current terminology.
