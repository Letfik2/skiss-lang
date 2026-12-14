# Foreign adoption conformance checklist

Non-normative review, 2026-11-14. Expectations derive from [SPEC-11](../specification/11-representation-dialect-and-bridge.md#initialization-and-raw-storage), [SPEC-06 cleanup](../specification/06-expressions-and-execution.md#completion-and-cleanup-order), and [DEC-PROTOCOL-002](../design/decisions/foreign-memory-provider.md). No compiler tests were executed.

## Reviewed cases

| Case | Required result |
| --- | --- |
| Authorized adoption, eligible C data pointer, valid positive u64 extent, consistent evidence and exclusive authority | Construction yields a region associated with the consumed handle and registered provider; no payload copy or allocation |
| Eligible null pointer and zero extent, with otherwise valid adoption contract | Empty region; no source read or byte-access authority; normal provider cleanup remains required |
| Eligible non-null pointer and zero extent, with otherwise valid adoption contract | Same empty-region behavior |
| Null pointer and positive extent | BadConversion |
| Detectable invalid alignment, range arithmetic, or inconsistent metadata | BadConversion under the construction validation contract |
| Integer or function-pointer argument | Compile error |
| Construction requiring silent removal of pointed-to const or deferred volatile/atomic access | Invalid; constructor does not grant those capabilities |
| Invocation outside authorized foreign adoption | Invalid; no public region-forging authority |
| Construction failure followed by adoption error return | Consumed foreign storage cleaned through its live ownership path; caller does not recover the handle |
| Constructed region remains local when control exits | Ordinary cleanup invokes matching provider release; no duplicate handle cleanup |
| Constructed region is returned | Ownership transfers out; local cleanup does not release the transferred region |
| Final region authority ends, including for an empty region | Matching provider release and established handle cleanup contract apply |
| Attempt to retain independent access authority after adoption | Invalid under the established ownership contract; private provider state is cleanup provenance only |
| Undetectably dangling pointer, false allocation extent, or continued foreign access | Foreign-contract violation; no promise of reliable BadConversion detection |

## Closure boundary

The adoption API decisions now cover construction, pointer eligibility, u64 extent, BEYOND effects, validation versus trust, zero extent, and normal ownership/cleanup. These cases are consistent with the accepted rules at the specification-review level. They are not proof of an implemented compiler.

Complete grammar/type-checking integration still needs to express the compiler-owned function's accepted sealed-pointer family and its association with the consumed adoption handle/provider. This must implement the selected contract rather than introduce another lifecycle policy. Broader borrowed-storage conversions remain separate incomplete mappings under OPEN-REPRESENTATION-002. This checklist does not close that umbrella item.
