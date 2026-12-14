# Foreign memory access comparison

Status: Research and recommendation only; no language decision.
Date: 2026-11-14

## Question and constraints

How do other languages connect foreign storage to native memory access, and can Skiss reuse its sealed C pointers and compiler-owned provider protocols without adding a general pointer type, new functions, or elaborate syntax?

Skiss already permits sealed header-derived C pointer carriers in foreign implementations. ForeignMemoryHandle supplies extent, alignment, initialization, and cleanup; ForeignMemoryProvider.adopt owns the transfer into MemoryRegion. The missing implementation detail is how the selected storage is connected to that region. Compiler-owned protocol status does not identify which arbitrary private field denotes that storage.

## Evidence

- Rust's unsafe slice::from_raw_parts takes a pointer and element count and creates borrowed slice access. The caller establishes initialization, alignment, valid extent, and lifetime. It does not transfer allocation ownership. [Official documentation](https://doc.rust-lang.org/std/slice/fn.from_raw_parts.html)
- Rust's Vec::from_raw_parts establishes an owning vector from a pointer, length, and capacity, subject to allocator and layout requirements. It is not a general adoption mechanism for arbitrary C allocations. [Official documentation](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.from_raw_parts)
- Go's unsafe.Slice constructs a slice over the array beginning at a supplied pointer, with a supplied length. This is an access construction, not a declaration of a foreign deallocator. [Official documentation](https://pkg.go.dev/unsafe#Slice)
- Java's MemorySegment combines an address with spatial and temporal bounds. Restricted reinterpret operations can attach size, an arena, and cleanup to native storage; subsequent access uses segment operations. [Official documentation](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/foreign/MemorySegment.html)

## Comparison and recommendation

All these examples explicitly connect a storage reference to a language-level access object. A pointer supplies location, not complete size, validity, lifetime, or release semantics. Region-based access is compatible with pointer-backed storage; unrestricted pointer arithmetic is not a prerequisite.

For Skiss, prefer the existing sealed C pointer carrier as the storage input, existing handle/provider contracts for ownership and cleanup, and MemoryRegion operations after adoption. The compiler need not know every foreign library's handle structure: provider code obtains the relevant pointer through header-backed operations. An opaque non-addressable token needs an API operation that exposes accessible storage before it can back a directly accessible region.

Two source-design directions remain possible: reuse existing conversion syntax in the privileged adoption context, or specify a compiler-recognized storage binding within the protocol implementation. The latter still needs an unambiguous binding and must not rely on arbitrary field-name inference. A provider-local pointer-to-region conversion would require an explicit narrow revision to the current prohibition on direct pointer-to-MemoryRegion conversion; it is not already authorized by compiler-owned protocol status. Neither direction is selected. First work through a minimal provider body to determine whether conversion syntax can carry the existing evidence without redundant operands or extra public machinery.

## Limits

Documentation research only; no prototypes, compiler changes, or benchmarks. This report does not specify exact adoption syntax, introduce general raw-pointer access, relax authority tracking, or select a new trust policy.
