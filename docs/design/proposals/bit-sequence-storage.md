# PROP-BIT-001 — Native sub-byte bit-sequence storage

- **Status:** Deferred proposal
- **Normative:** No
- **Related item:** `OPEN-REPRESENTATION-009`

## Purpose

Preserve the accepted direction for possible native sub-byte storage without adding it to the current language or blocking fixed byte-addressed aggregate layout. Inclusion must be reconsidered only when concrete representation work shows that backing integers or byte arrays plus operations are materially insufficient.

## Proposed direction

If adopted, the representation dialect gains a nonnumeric one-bit representation value and fixed-length bit sequences. `bit[N]` is the current schematic spelling: it denotes `N` logical bits rather than a machine integer and carries no inherent signedness or arithmetic behavior.

Within an `ordered<N>` struct, consecutive bit-sequence fields occupy consecutive physical bits and may share bytes:

```text
ordered<1> struct Header {
    kind: bit[3]
    urgent: bit[1]
    length: bit[12]
}
```

An anonymous `_: bit[K]` segment would provide inaccessible bit padding. A following byte-addressed field would require the current bit position to be byte-aligned, and the aggregate's final bit extent would have to reach a complete byte before normal byte-size and aggregate-alignment validation.

Bit-sequence fields remain ordinary named values for initialization, equality, copying, indexing, and temporary access. Reads and writes are compiler-lowered to masks, shifts, byte operations, or target-valid wider operations. A named sub-byte field has no independently addressable byte location and must not establish one through temporary access.

Conversion between a bit sequence and a sufficiently wide exact unsigned representation integer is explicit. A bit sequence has no implicit numeric interpretation, arithmetic, or signed extension. Exact conversion behavior, literals, truncation, and extension remain future decisions.

Compiler-owned inspection would distinguish bit extent and bit offset from byte size and byte offset, with operations analogous to `bitSizeOf` and `bitOffsetOf`. Exact names remain undecided.

## Safety and concurrency direction

Fields sharing a physical storage unit cannot automatically be treated as independently mutable concurrency locations. Initial safe direction treats overlapping storage units as one mutable location: concurrent reads remain possible under ordinary rules, while mutation overlapping another access requires synchronization or stronger compiler proof. No implicit atomic bit update is promised.

Ordinary memory access must remain safe on every target. Volatile, device-memory, atomic, and foreign-access contracts are separate because required access width, read-modify-write behavior, and side effects may differ. Adoption of `bit[N]` would not by itself authorize those operations.

## ABI boundary

Native bit-sequence layout would use one compiler-defined canonical bit-ordering rule. It would not automatically claim compatibility with C or C++ bit-fields, whose container selection, endianness mapping, access widths, and compiler/ABI rules differ. ABI bindings may continue to represent foreign bit-fields with backing bytes or integers plus generated access operations. Any direct mapping requires an explicit ABI-profile contract.

## Non-goals

- no inclusion in the current implementation scope;
- no general-purpose native union or overlapping ordinary fields;
- no implicit arithmetic or signed interpretation;
- no automatic C/C++ bit-field compatibility;
- no volatile, device, or atomic semantics;
- no decision on representation-level bitwise operator syntax.

## Questions deferred with the proposal

- final `bit`, `bits`, and fixed-length spelling;
- canonical physical bit order within and across bytes;
- sequence-index to unsigned-integer significance mapping;
- literal and explicit conversion forms;
- standalone materialized byte size versus logical bit size;
- interaction with general arrays and nested aggregates;
- exact concurrency granularity and any proven disjoint-bit optimization;
- ABI-profile mappings and generated binding behavior;
- volatile, device-memory, and atomic access contracts.

## Reconsideration criteria

Reconsider inclusion when a concrete supported use case—such as binary protocols, packed GPU formats, hardware registers, or generated foreign bindings—shows repeated need for independently named sub-byte fields and demonstrates that explicit backing integers or bytes plus operations create material safety, correctness, or usability problems. Any future proposal should compare that evidence against implementation and verification cost.
