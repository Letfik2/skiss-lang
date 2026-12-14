# DEC-LAYOUT-002 — Checked memory requests and layout inspection

- **Status:** Accepted layout-query API, behavior, and applicability; grammar integration remains open
- **Date:** 2026-10-11
- **Last updated:** 2026-11-18

## Context

DEC-PROTOCOL-002 uses ordinary representation integers for extent and alignment. DEC-LAYOUT-001 selects target-supported positive power-of-two alignment. SPEC-11 defines MemoryRequest, provider allocation, and compiler-owned layout inspection, but request validation, zero-byte requests, and offset-query applicability remained unspecified.

## Decision

### Checked request construction

Creating a MemoryRequest checks the supplied extent and alignment. Its validation result is `MemoryRequest | error<BadConversion>`: invalid operands produce the ordinary typed BadConversion error rather than requiring the caller to prove validity before construction.

Successful construction establishes a target-addressable positive byte extent and target-supported positive power-of-two alignment, with the existing contextual overflow and target-compatibility constraints. Request validation happens when making the request, before a provider receives it. It does not allocate the requested storage. MemoryProvider.claim and allocator allocation retain their existing Allocation result contracts; foreign adoption retains its distinct BadConversion contract.

P5-MEMORY-03 subsequently accepts the ordinary compiler-provided factory API:

```text
compiler MAPPING makeMemoryRequest(extent: u64, alignment: u64)
    -> MemoryRequest | error<BadConversion>
```

Ordinary invocation and propagation apply, for example `request: MemoryRequest = try makeMemoryRequest(size, alignment)`. The accepted name, parameter types, MAPPING contract, and validation result add no method to MemoryProvider or public nominal evidence type. The accepted MemoryProvider protocol consumes an already-valid request through claim.

P5-COMPILER-01 subsequently selects a bodyless compiler intrinsic explicitly marked `compiler`, under [DEC-COMPILER-001](compiler-owned-bodyless-callables.md). Its typed contract and documented validation behavior remain inspectable; there is no Skiss implementation body. That decision also retrospectively marks existing bodyless compiler operations and retains plain protocol declarations. Exact complete grammar integration remains open.

### Positive request extents

A request's minimum byte extent must be positive. Zero is invalid and cannot produce a successful MemoryRequest through checked construction. The user prefers this initial restriction because zero could suggest that any extent is acceptable and permitting zero later is easier than restricting an accepted default.

This decision concerns requests only. It does not change ordinary array dimensions or independently prohibit zero-extent regions from other operations, nor does it settle foreign null-pointer conversion. Providers may still return a compatible region larger than the requested minimum.

### Read-only request and region metadata

P5-MEMORY-04 selects read-only extent() and alignment() methods for both MemoryRequest and MemoryRegion. These are bodyless compiler MAPPING methods with temporary const receivers and u64 results:

```text
-- MemoryRequest methods
compiler MAPPING extent(this: MemoryRequest) -> u64
compiler MAPPING alignment(this: MemoryRequest) -> u64

-- MemoryRegion methods
compiler MAPPING extent(this: MemoryRegion) -> u64
compiler MAPPING alignment(this: MemoryRegion) -> u64
```

Request methods report the validated minimum extent and required alignment. Region methods report the region's current extent and established alignment. Ordinary method invocation applies, for example request.extent() and region.alignment(). No ownership transfer, mutation, storage access authority, or raw address is exposed. Read-only public fields are not selected. The factory and metadata methods follow DEC-COMPILER-001's explicit compiler-declaration convention.

### Field-offset inspection

Field-offset inspection accepts both ordered<N> and default-layout representation structs, subject to ordinary field visibility. It reports the field's actual byte offset from the start of the concrete struct representation for the selected compiler and target. It is inspection, not an explicit field-placement declaration.

Default-layout results carry no stability guarantee across targets or compiler versions. Default placement remains compiler-controlled. Ordered layout still derives placement from declaration order and explicit padding. Semantic source gains no physical layout access; sealed C carriers and deferred general reflection retain their separate contracts. Field-offset selection uses a compile-time string name.

Field-offset inspection uses `value.byteOffset("fieldName")` with a compile-time string naming a visible stored field of the receiver. The compiler checks the name and ordinary field visibility; runtime name lookup, first-class field values, and a dedicated field-identity selector are not introduced. The string contains one field name resolved through ordinary visible member lookup, including unambiguous promoted stored fields declared with `<-`. Dotted paths are not supported. The selected field must lie within the receiver's direct representation; promotion does not establish physical flattening or access to separately allocated storage. Offsets are relative to the queried receiver, including any enclosing inline field offsets. Invalid, inaccessible, ambiguous, or physically inapplicable selections are compile errors. `byteOffset` is a bodyless `compiler MAPPING` method with a temporary const receiver and no recoverable errors. Its result type is `u64`, consistent with the other layout and memory-extent queries.

### Instance-based public layout inspection

P5-LAYOUT-02 selects the instance-based direction for public size/alignment/field-offset queries, including fixed-size representation types. The user prefers one consistent model with runtime-dependent representations. Required instance access follows ordinary temporary-access and lifetime rules.

For fixed-size layouts, tooling may obtain layout facts from source/compiler data without a runtime instance. This does not introduce a separate public type-designator query form, runtime type values, or general reflection. Runtime-dependent physical extent requires the relevant shape or instance information; it does not imply that every property, such as alignment or field offset, must itself vary at runtime.

The instance operand model is confirmed. No public type/member-designator query syntax was selected. Size/alignment methods and their applicability are selected below; grammar integration remains open.

### Direct representation size

P5-LAYOUT-03 selects the queried instance's direct representation bytes, including inline fields, inline array elements, and padding. The result excludes separately allocated owned backing storage, recursively owned objects, and allocator bookkeeping outside that direct representation.

For a descriptor-plus-buffer array representation, the query counts the descriptor's direct bytes rather than its separately allocated element buffer. For an inline runtime-sized representation it includes the inline elements, and its size may depend on the instance's shape. These examples do not select how the compiler represents arrays. Region backing extent remains available through the separately accepted MemoryRegion.extent() metadata contract.

This is physical layout inspection, not a recursive owned-memory accounting facility. No traversal, shared-allocation counting rule, or foreign-memory accounting policy is introduced. The size-query method contract is selected below.

### Size and alignment methods

`value.byteSize()` and `value.byteAlignment()` are bodyless `compiler MAPPING` methods with temporary const receivers, `u64` results, no recoverable errors, and ordinary member-conflict/overload rules. Alignment reports required representation alignment when independently stored, not current storage alignment. Size and alignment queries apply to ordinary representation-side values, including scalars, structs, arrays, and sums, when their concrete representation is known. Field-offset queries remain restricted to visible stored struct fields under the existing selection rules. Semantic code and sealed C carriers do not gain access to these queries. Grammar integration and conformance review remain open.

Size retains direct representation bytes. A packed field requiring alignment 4 reports 4 even if its storage alignment is only 1. This grants no stronger storage authority and does not change safe packed-field access.

## Remaining work

Complete grammar integration and review representative conformance cases against the accepted applicability rules. Factory and request/region metadata signatures, bodylessness, compiler modifier, instance-based public layout direction, and direct-representation size meaning are selected. OPEN-REPRESENTATION-003 and OPEN-PARSER-001 remain Open; no chapter readiness status changes.

## Evidence

- P5-MEMORY-01, user: "B, if we can check and return a typed error, that's better. We should check when we try to make the request; was that in an interface?"
- P5-MEMORY-02, user selected B for now, noting that zero could mean "anything's fine" and allowing it later would be easier.
- P5-LAYOUT-01 initially received a conditional answer about intentional offsets. After clarification that the question concerns reading actual offsets, user: "No — Also inspect default representation layout". This confirms option A from the original applicability question; the conditional response is not recorded as selection of B.
- P5-MEMORY-03, user on 2026-10-12: "Looks good." This accepts the proposed factory signature. The following compiler-keyword and internals-inspectability questions are recorded separately rather than silently selecting a body model.
- P5-COMPILER-01/02, subsequent answers on 2026-10-12 select the marked bodyless factory, retrospective compiler-callable marking, and plain protocol declarations under DEC-COMPILER-001.
- P5-MEMORY-04, user on 2026-10-12: "A sounds good." This selects the proposed read-only compiler MAPPING metadata methods with temporary const receivers and u64 results.
- P5-LAYOUT-02, user on 2026-10-12 prefers instances for fixed-size queries as well as runtime-dependent representations, and says fixed-size tooling facts may be fetched from source/compiler data. This selects the instance-based public direction, not a separate public type-query syntax; complete runtime-size contracts remain open.
- P5-LAYOUT-03, user on 2026-10-12: "A — Direct representation bytes". Direct inline representation is counted; separately allocated owned backing storage is excluded.
- [DEC-LAYOUT-001 alignment domain](power-of-two-alignment.md)
- [DEC-PROTOCOL-002 contextual extent/alignment](foreign-memory-provider.md)
- [SPEC-11 request contract](../../specification/11-representation-dialect-and-bridge.md#initialization-and-raw-storage)
- [SPEC-11 aggregate layout and inspection](../../specification/11-representation-dialect-and-bridge.md#aggregate-layout-direction)
- [Phase 5 answer log](../../implementation/blockers.md#independent-memorylayout-question-batch)

- P5-LAYOUT-04, user on 2026-11-14: "1. A sounds good. 2. A". Accepts the byte-prefixed method API and required-representation alignment with the proposed callable, receiver, result, error, and member-integration contracts.

- P5-LAYOUT-05, user on 2026-11-14 selected B: compile-time string field names. Rationale: a bare identifier selector would need first-class fields or explicit field-identity access syntax.

- P5-LAYOUT-06/07, user on 2026-11-14 accepts promoted-field lookup and compiler MAPPING, temporary const receiver, and no-recoverable-error contracts; questions u64 as unnecessarily large. Offset result type remains open, without changing accepted size/alignment result types.

- P5-LAYOUT-07 completion, user on 2026-11-14 accepts u64 for consistency with similar functions after clarifying that the concern was storage cost. No narrower result or target-sized integer type is introduced.

- P5-LAYOUT-08, user on 2026-11-18: "Yes." Accepts size/alignment queries on ordinary representation-side values, including scalars, structs, arrays, and sums, when their concrete representation is known. Field-offset queries remain restricted to visible stored struct fields; semantic code and sealed C carriers retain their restrictions.
