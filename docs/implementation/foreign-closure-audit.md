# Foreign interoperability closure audit

Date: 2026-11-14. Specification audit only; no compiler implementation or executable conformance suite was found or run. This report distinguishes established behavior, documentation work, and the now-resolved foreign-owned-storage scope question. The user accepted the helper-based scope reconciliation after reviewing Vulkan; the audit itself does not close an umbrella blocker.

## Audit basis

- [SPEC-11 foreign bindings and memory](../specification/11-representation-dialect-and-bridge.md): C operations, conversions, regions, providers, and borrowed-access promises.
- [DEC-ABI-001](../design/decisions/c-abi-foreign-bindings.md): closed adapter surface and existing helper/shim extension path.
- [DEC-PROTOCOL-002](../design/decisions/foreign-memory-provider.md): accepted adoption, construction, ownership, and cleanup.
- [DEC-BRIDGE-005](../design/decisions/semantic-operations-and-owned-handoffs.md): owner-dependent views stay inside representation implementations; semantic handoffs must satisfy full value contracts.
- [DEC-BRIDGE-006](../design/decisions/opaque-bridged-types-and-cleanup.md) and [DEC-BRIDGE-007](../design/decisions/bridge-lifecycle-interfaces.md): opaque resources and established lifecycle hooks.
- [SPEC-06](../specification/06-expressions-and-execution.md) and [SPEC-08](../specification/08-ownership-lifetimes-and-state.md): ordinary evaluation, effects, access, ownership, and cleanup.
- [DEC-SCOPE-001](../design/decisions/first-compiler-scope.md): open baseline capabilities cannot silently be deferred to avoid specifying them.
- Latest user clarification: a foreign-to-Skiss conversion establishes the target Skiss value contract. Copying or storage reuse is an implementation choice only where that contract is preserved. The proposed temporary-array interpretation of ordinary pointer-to-array conversion was rejected.

## Concrete case matrix

| Case | Existing route | Audit disposition |
| --- | --- | --- |
| C integer/status to Skiss numeric value | Explicit numeric to; defined partial mappings use BadConversion | Settled policy; enumerate concrete profile mappings |
| C bool | Explicit total mapping to/from Skiss bool | Settled |
| Read fields of a returned C struct or fixed array | Sealed projections followed by explicit constituent conversions | Settled; no automatic whole-aggregate descriptor needed |
| Read a C struct available only through a pointer | Header getter/helper returning a scalar or struct carrier; then ordinary conversions | Expressible through accepted helper path; no C dereference syntax required |
| C-owned buffer with known count, needed as an ordinary Skiss array | Target-shaped value conversion with complete Skiss ownership/validity semantics | Existing direction; write element-mapping and materialization rules, not a borrowed-array reinterpretation |
| Empty copied buffer, including null | Empty nonoptional array without source reads | Settled |
| Foreign null mapped to an optional target | none under the existing target-led contract | Settled |
| NUL-terminated foreign data | Header length/copy/helper call establishes explicit shape/framing; then value conversion and encoding handling | Existing extension path; no required new sentinel descriptor or implicit encoding |
| Pass Skiss storage read-only to C | Explicit pointer conversion, call-bounded access; permitted temporary materialization | Settled |
| Pass Skiss storage mutably to C | Exact compatible writable conversion, or C-local output and explicit translation | Settled; no hidden copy-back |
| C fills local output storage | Ordinary mut C-local, foreign-established state, success-path interpretation, explicit conversion | Settled; no out keyword or new assertion statement |
| Adopt independently owned foreign allocation | ForeignMemoryHandle, adopt, makeMemoryRegion, ordinary region operations | API decisions settled; detailed cases in foreign-adoption-conformance.md |
| Empty adopted region | Eligible null/non-null pointer, zero byte length, no byte-access authority, retained cleanup | Settled |
| C retains outbound storage | Unique backing transfer or owned copy into a handle; existing release/adoption readiness rules | Settled; no new retention marker |
| Opaque non-memory C resource such as a file/library token | Accepted nominal-resource/opaque-bridge backing and cleanup; foreign operations remain in its implementation | Existing architectural route; integrate hidden-carrier backing with lexical rules, do not invent MemoryRegion ownership for non-memory tokens |
| Synchronous callback/indirect C call | Explicit full function-pointer conversion; established same-thread, no-escape, error/crash rules | Settled |
| Foreign bit-field or flexible-tail operation | Typed header helper/shim; fixed members remain projectable, owned tail storage may also use a region | Settled extension path |
| Operations on storage still owned by C | Compatible header-declared C functions/helpers/shims | Selected baseline; no separate native borrowed-memory facility |

## Resolved: operations on C-owned storage

Consider a C callback receiving a writable buffer that must remain C-owned. Skiss needs to update that exact buffer before returning. An ordinary owned-array conversion does not by itself promise updates to the original allocation. MemoryRegion adoption is not applicable without ownership transfer. The accepted foreign surface forbids raw pointer dereference/indexing and hidden copy-back.

A header-declared helper can operate on the pointer, with inputs and outputs explicitly converted at the adapter boundary. This already expresses the behavior through the supported C extension path. What it does not provide is a native Skiss loop directly indexing that foreign allocation without a separate access contract.

Choice A: accept helper/shim calls as sufficient for this case in the initial foreign surface. Keep value conversion, owned-region adoption, and existing C calls; do not introduce a separately exposed incoming borrowed-memory facility. Recommend A given the user's preference for full Skiss value semantics and minimal new surface. It is an explicit reconciliation/narrowing of old direct incoming-borrow wording, not a silently completed implementation of that wording. DEC-SCOPE-001 requires user approval before treating that obligation as removed or satisfied through a reduced native surface.

Choice B: require native Skiss in-place access while C retains ownership. Then one concrete bounded-access mechanism still needs specification, confined to representation implementations. It must not disguise a foreign borrow as an ordinary owned array. Exact API and ownership representation should be designed only if this capability is retained.

After reviewing Vulkan as a specification example, the user selected A under P5-FOREIGN-AUDIT-03. The current specification supersedes the native incoming-borrow promise with helper-based operations on foreign-owned storage. The alternatives above retain the audit rationale, not a pending question.

## Stale questions and integration work

The old proposal's carried-forward list predates accepted scalar/projection, retention, provider, callback, and trust decisions. It must not be used as an independent list of new decisions. Likewise, the layout registry's remaining C aggregate-descriptor wording predates the explicit projection/no-automatic-whole-mapping policy.

The following are specification-authoring tasks, not presently demonstrated new preference questions:

1. Consolidate concrete conversion cases: scalar, shaped copied arrays, optional null, empty arrays, materialization errors, and explicit aggregate constituents. No implicit nominal conversion or hidden mutation follows from compiler copy elision.
2. Integrate the accepted makeMemoryRegion pointer family, u64 operand, BEYOND kind, lexical restriction, and consumed-handle/provider association into grammar and static semantics. Internal bookkeeping is an implementation choice; observable ownership and cleanup are already fixed.
3. Reconcile general carrier-confinement wording with already permitted hidden provider/resource backing. C carriers must remain inaccessible as ordinary exported values; existing resource semantics do not authorize public C fields. A concrete irreconcilable example, if found, would justify a targeted follow-up, but no new resource-storage policy is proposed here.
4. Turn the matrix and adoption checklist into normative valid/invalid examples, verify cross-links, remove stale unresolved claims, and then update canonical statuses. Conformance examples can be reviewed now; execution awaits a compiler.

With A accepted, remove or reconcile the direct incoming-borrow promise and generic supplemental-fact placeholders only where the case inventory shows that target shape, existing handle evidence, ordinary foreign contracts, or helper calls already supply the requirement. The previous preference for facts at conversion remains applicable wherever actual operands are needed; it did not approve an assertion mini-language.

B is not selected. Native incoming borrowed-access syntax is therefore not an implementation blocker. Specification closure requires coherent written contracts and paper conformance cases, not a compiler build or runtime experiment.

## Status boundaries

OPEN-REPRESENTATION-004 (ABI/calling conventions) remains Resolved. The [chapter review](blockers.md#chapter-readiness-review) closed the foreign, layout and bridge tickets after checking their integrated productions. Volatile/atomic special access, additional ABI/address-space profiles, retained/asynchronous callbacks, and narrower foreign callable effects are not new baseline tasks introduced by this audit.
