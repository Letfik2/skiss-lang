# DEC-PROTOCOL-003 — Registered text-encoding conversions

- **Status:** Accepted TextEncoding API and conversion policy; grammar integration and boundary validation remain open
- **Date:** 2026-10-11

## Context

OPEN-REPRESENTATION-001 selected library-defined encoded storage and codecs, without a compiler-defined encoded-text aggregate. DEC-BRIDGE-009/011/012 require explicit text crossing, but semantic-only values cannot be forwarded to ordinary representation helpers. General string access remains deferred. The user proposed an encoding protocol so regular `to` syntax can request compiler-mediated conversion through library implementations and registrations.

## Decision

Text conversion inside a bridge uses ordinary explicit `to` conversion syntax, mediated by the compiler through a compiler-owned encoding protocol. Libraries may implement and register that protocol. Under P5-TEXT-04, one registered implementation provides both directions: encoding `str` to its encoded result type and decoding a value of that encoded type to `str`. The encoded target type selects encoding; the encoded source type selects decoding. Separate encoding and decoding registrations are not selected. The protocol follows DEC-PROTOCOL-001's compiler-owned contract and general registration model; it is not an ordinary user-declared interface with implicitly acquired compiler privileges.

The protocol is a specific compiler-understood text-conversion family. This does not introduce arbitrary user-defined nominal `to` dispatch. Encoded storage and implementation objects retain ordinary library-defined representation types; no compiler-defined `EncodedText` aggregate or public character type is selected.

Under P5-TEXT-02, the user selects the encoded result type as the right-hand side of `to`. A conversion has the shape `text to Utf8Text`, where `Utf8Text` is an illustrative ordinary library-defined encoded-storage type, not a reserved identifier. The compiler uses the encoding protocol's registration relationship to provide conversion to that target. A registration name is not the selected right-hand target.

Under P5-TEXT-03/04, each text conversion requires exactly one eligible registered implementation for its encoded target or source type. Multiple eligible registrations are a compile error; conversion does not select by declaration order, priority, or an explicit codec selector. Selectable variants such as `FastUtf8` and `CompactUtf8` must be genuinely distinct nominal encoded result types, not alternative names selecting codecs that both produce one `Utf8Text` type. Their values retain ordinary nominal compatibility rules; sharing UTF-8 encoding or physical storage shape does not make them interchangeable.

This selects option A after discussion of registered target names. It preserves the P5-TEXT-02 encoded-type target rather than introducing registration-name or conversion-descriptor targets. Registration does not implicitly create those encoded types. Under P5-TEXT-12, encoding registrations follow the same access rules as functions: ordinary lexical/module lookup, qualification, visibility, and direct-import rules in SPEC-04 determine accessibility. An eligible registration must be accessible at the conversion site and proved live under the existing registration contract. Merely belonging to the compiled module closure does not make an otherwise inaccessible registration eligible. Ordinary name shadowing remains applicable; there is no additional preference based on encoded-type proximity, registration order, or a new codec lookup layer. The detailed type-to-protocol relationship remains open; this answer does not impose program-wide registration uniqueness independently of conversion eligibility.

The user's original `str to _` describes the conversion shape rather than confirming a literal wildcard or inferred-target `_` production. P5-TEXT-13 subsequently confirms the protocol name and signatures below.

Under P5-TEXT-05, the compiler owns `str` traversal and construction and invokes library codec hooks over representation-level Unicode scalar values. Codec bodies do not receive semantic `str` or privileged general string traversal/construction operations. Complete incremental hook, encoded input/output access, validation, and publication contracts remain open. This selects compiler-driven hooks rather than the earlier alternative of protocol-local semantic-text access; it exposes no raw `str` storage and introduces no public character type.

Under P5-TEXT-06, each conversion has fresh private incremental codec state, created by the registered implementation. Encoding/decoding progress, including partial decode sequences, is not stored as shared mutable progress in the registered instance. Independent conversions use independent progress state. The conversion's state follows ordinary access, lifetime, failure, and cleanup rules. Concrete state types are supplied by each implementation through the generic contract accepted under P5-TEXT-13. This does not itself establish concurrency safety for every other dependency or effect of an implementation.

Compiler-mediated invocation does not authorize direct forwarding of semantic-only values into arbitrary helpers or general representation source.

Under P5-TEXT-09, every encoding protocol hook declares `WITHIN`. Hooks may manipulate explicitly supplied per-conversion state and use allocation only under ordinary contracts; they may not access ambient resources or invoke foreign C. Compiler-mediated hook invocation retains the declared WITHIN contract rather than narrowing to a stronger concrete implementation. Bare BEYOND encoding hooks and foreign-backed codec implementations are not selected. Ordinary MAPPING/allocation restrictions and concurrency checking still apply; this decision does not change the universal BEYOND contracts of bridge lifecycle hooks.

Under P5-TEXT-10, the protocol uses a five-hook organization: begin encoding, encode scalar steps, finish encoding, begin decoding, and decode scalar steps. The decoding step returns `none` only after the complete encoded input and final decoder state are valid. A truncated sequence or otherwise invalid final state returns `BadConversion`; no shorter successful string is published. There is no separate finish-decoding hook. Ordinary state cleanup follows successful completion or failure. P5-TEXT-13 confirms the identifiers, ownership/access signatures, and error sums.

Under P5-TEXT-11, scalar hook inputs and successful decoder scalar outputs use ordinary `u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}`. The type excludes surrogate code points and values above U+10FFFF. The compiler supplies valid scalar inputs from `str`, and codecs establish scalar validity before returning decoded values through ordinary type/refinement rules. An output that cannot satisfy the declared scalar domain is a type error, not an automatically accepted raw integer awaiting an extra compiler guard. Malformed encoded input still produces the declared BadConversion result. No nominal character type or type alias is introduced.

## Accepted generic and signature contract

The single-letter naming rule gives the P5-TEXT-13 contract the spelling `TextEncoding<E, S, D>`. All three are ordinary generic **type parameters**: E is the encoded value type, S is the encoding-state object type, and D is the decoding-state object type. The `state` arguments in hook invocations are runtime instances of S or D, freshly created per conversion. These are not typestate labels or runtime values passed as generic arguments. Separate state parameters permit different concrete types but do not require them to differ. No associated-type declaration mechanism is added.

The accepted hook names and signatures are `beginEncode`, `encodeScalar`, `finishEncode`, `beginDecode`, and `decodeScalar`, with their canonical typed declaration inventory in [SPEC-11](../../specification/11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution). Receivers and decoded input have temporary const access; scalar steps have temporary mutable state access. `finishEncode` receives consuming unique mutable encoding-state authority. Decoder input is supplied on each step, so state does not retain a temporary borrowed-input field. Encoding state owns partial output until ordinary finalization transfers a complete E value.

The signatures explicitly declare Allocation in every potentially allocating hook across allocator contexts, with BadConversion in every hook except beginEncode. The encoding step returns the ordinary success value none, not a no-result success. Conversion-visible allocation failure still follows the selected allocator and established proofs; fixed hook declarations do not introduce a new allocator mode or implicit error. Normal ownership, initialization, result placement, access, cleanup, and callable checking apply to generated calls and state/result destruction.

## Preserved contracts and supersession

This extends OPEN-REPRESENTATION-001's library-only conversion mechanism with compiler-mediated protocol invocation. It preserves ordinary encoded-storage types, library codec algorithms, the required ASCII/UTF-8/UTF-16LE/BE/UTF-32LE/BE baseline, explicit malformed/unrepresentable-input handling, and separate framing contracts. Conformance alone does not prove arbitrary codec algorithms correct.

Under P5-TEXT-07, explicitly written text `to` performs checked codec validation. Its ordinary result includes the target or declared conversion-error alternatives when invalid or unrepresentable input is possible; callers handle or propagate those errors under ordinary rules. Encoding may reject an unrepresentable semantic scalar, and decoding may reject malformed encoded input. No silent replacement, undeclared bridge error, or partial successful result is introduced. Allocation retains its existing allocator-governed contract rather than being relabeled as a text-validity error.

Under P5-TEXT-08, the ordinary compiler-owned `BadConversion` identity represents both malformed encoded input and semantic text unrepresentable in the target encoding. The text-validity result alternative is therefore `error<BadConversion>` when that failure is possible. Separate standard validity-error identities and codec-specific validity-error domains are not selected. Allocation retains its separate established contract.

This is a text-specific extension to DEC-BRIDGE-004's proof-only logical conversion policy, consistent with SPEC-06's ordinary partial-conversion model. The programmer explicitly requests a checked text conversion through `to`; the enclosing semantic bridge contract must admit every propagated failure, or its body must handle it. Numeric and other logical mappings retain their established proof-only requirements. Successful semantic publication still requires complete validity, initialization, ownership, lifetime, and cleanup obligations. Ordinary partial-conversion rules govern exclusion of error alternatives from established proofs.

General semantic string access remains Deferred under OPEN-STRING-001. This decision does not close OPEN-BRIDGE-001, OPEN-BRIDGE-002, or OPEN-PARSER-001 or promote any chapter's readiness status.

## Remaining questions

[PROP-TEXT-001](../proposals/text-encoding-protocol.md) preserves the discussion, accepted signature snapshot, and alternatives. SPEC-11 owns the accepted contract.

- Complete grammar integration with ordinary protocol, generic, registration, callable, and conversion productions.
- Boundary validation against ordinary result placement, state lifetime, cleanup, and effects; no additional signature model is required.
- Remaining numeric conversion cases and other bridge/representation dependencies stay under their canonical open items.

## Evidence

- User on 2026-10-11: "I feel like, we might want `str to _` in the bridge, so then I feel like a protocol might be the cleanest? Compiler does the conversion through regular syntax, libraries can implement and register."
- P5-TEXT-02, user answer on 2026-10-11: "A — Encoded result type". Type-directed conversion is selected; registration-name targets are not.
- P5-TEXT-03, user answer on 2026-10-11: "No, good point. Let's keep to A and force e.g. FastUtf8 and CompactUtf8 to be different types." Ambiguous eligible registrations are rejected; selectable variants use distinct nominal result types. The earlier leaning toward B was tentative and is not an accepted decision.
- P5-TEXT-04, user answer on 2026-10-11: "A — One implementation, both directions". Encoding and decoding share one registered protocol implementation, selected through encoded target/source type; independent directional registrations are not selected.
- P5-TEXT-05, user answer on 2026-10-11: "B — Compiler-driven scalar codec hooks". The compiler owns `str` traversal/construction; codec hooks operate on representation-level Unicode scalar values without receiving semantic text.
- P5-TEXT-06, user answer on 2026-10-11: "A — Fresh state per conversion". Registered implementations create fresh private incremental state for each conversion rather than keeping shared conversion progress in the registration.
- P5-TEXT-07, user answer on 2026-10-11: "A — Checked text to with declared errors". Explicit text conversions perform checked codec validation with ordinary declared error results; this is the text-specific extension to proof-only bridge conversions described above.
- P5-TEXT-08, user answer on 2026-10-11: "B — BadConversion for both cases". Malformed encoded input and unrepresentable target text share the existing ordinary `BadConversion` identity; allocation remains separate.
- P5-TEXT-09, user answer on 2026-10-11: "A — WITHIN hooks, explicit state only". All encoding hooks use fixed WITHIN contracts; ambient effects and foreign C calls are unavailable in codec implementations. Ordinary allocation/MAPPING rules remain in force.
- P5-TEXT-10, user answer on 2026-10-11: "A — Final validation in decoding step". The selected five-hook organization performs final decoding validation before returning none and uses ordinary state cleanup rather than a separate decoding-finish hook.
- P5-TEXT-11, user answer on 2026-10-11: "A — Domain-refined u32 scalar contract". Hook inputs and successful decoded scalars use the ordinary u32 Unicode scalar domain, established through normal type/refinement rules rather than a raw-output compiler validation guard.
- P5-TEXT-12, user answer on 2026-10-11: "Same as function access". Codec registrations reuse ordinary function accessibility, lookup, visibility, qualification, and direct-import rules, with the existing registration lifetime requirement. No new access layer or compilation-closure-wide discovery is selected.
- P5-TEXT-13, clarification and confirmation on 2026-10-11: user initially said the signatures looked good in general but asked whether E/ES/DS were generics or states. After clarification that all three are generic type parameters and ES/DS name runtime state-object types, user: "All right, approve it then." This confirms the protocol name/type application, five hook names, temporary receiver/input and mutable step access, consuming finalization, none success, and explicitly declared error sums from the candidate inventory.
- [DEC-PROTOCOL-001 compiler-owned protocols and registration](protocol-registration.md)
- [SPEC-04 function access and lookup](../../specification/04-names-modules-and-programs.md#scope-lookup-and-overloads)
- [DEC-BRIDGE-012 complete conversion coverage](dialect-difference-conversion-coverage.md)
- [SPEC-11 semantic text and encoded storage](../../specification/11-representation-dialect-and-bridge.md#semantic-values-in-the-representation-dialect)
- [Phase 5 text-conversion discussion](../../implementation/blockers.md#next-unresolved-group-text-conversion-mechanism)
