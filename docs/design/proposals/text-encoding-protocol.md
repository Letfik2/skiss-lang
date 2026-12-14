# PROP-TEXT-001 — Compiler-driven text codec hook pipeline

- **Status:** Signature contract accepted under P5-TEXT-13; retained discussion record, with SPEC-11 as canonical owner
- **Date:** 2026-10-11
- **Owning work:** OPEN-BRIDGE-001, OPEN-BRIDGE-002, and dependent OPEN-PARSER-001
- **Accepted basis:** [DEC-PROTOCOL-003](../decisions/registered-text-encoding-conversions.md)

## Confirmed constraints

- Text conversion uses explicit bridge-local `to` with ordinary encoded types.
- One registered implementation supplies encoding and decoding, selected through encoded target/source type. Each conversion requires exactly one eligible registration; ambiguity is a compile error.
- P5-TEXT-12 reuses ordinary function access/lookup for registration accessibility and existing registration lifetimes. Compilation-closure membership alone grants no access, and no new codec access layer is introduced.
- Selectable codec variants use distinct nominal encoded types.
- The compiler traverses and constructs `str`; library codec hooks operate on representation-level Unicode scalar values without receiving semantic `str`.
- Hook scalar inputs and successful decoded scalar outputs use ordinary `u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}` under P5-TEXT-11. Codecs establish that domain through normal type/refinement rules; no character type or raw-output compiler guard is selected.
- Each conversion has fresh private incremental state created by the registered implementation.
- Every hook declares and is invoked as WITHIN. Ordinary allocation, access, lifetime, cleanup, and concurrency rules apply; ambient effects and foreign C calls are unavailable.
- Checked validity failures use `BadConversion`; allocation retains its separate existing contract. No silent replacement or partial successful result is permitted.

## Selected five-hook organization

P5-TEXT-10 selects these five responsibilities and completion sequencing. P5-TEXT-13 subsequently accepts the names and typed signatures. This table is a non-normative summary; [SPEC-11](../../specification/11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) owns the contract. Complete concrete grammar remains tracked by OPEN-PARSER-001.

| Accepted hook | Responsibility | Successful output |
| --- | --- | --- |
| `beginEncode` | Create fresh private encoding state. | Encoding state. |
| `encodeScalar` | Receive one Unicode scalar from compiler traversal and update explicit encoding state/output. Reject an unrepresentable scalar with BadConversion. | Ordinary success; output remains in state. |
| `finishEncode` | Finalize encoded output and transfer it out of encoding state. | One complete value of the selected encoded type. |
| `beginDecode` | Create fresh private decoding state for the supplied encoded input. | Decoding state. |
| `decodeScalar` | Inspect encoded input using ordinary representation code; advance decoding state and yield a scalar, report invalid input, or establish complete end-of-input. | One scalar, or none only after complete successful input validation. |

Encoding sequence: begin, zero or more scalar steps driven by compiler traversal, then finish. Decoding sequence: begin, scalar steps driven by the compiler until none or failure. The compiler constructs the semantic text from successful scalar outputs. It publishes no result until complete decoding succeeds. On failure, ordinary cleanup covers incremental state and partial output.

In the selected five-hook model, `decodeScalar` performs final pending-sequence and terminal-state validation before returning none. Input ending midway through an encoded scalar produces BadConversion, never a shorter successful string. No separate decoding finish hook is selected; remaining ordinary state cleanup follows the existing rules.

The discussed alternative sixth `finishDecode` hook is not selected. It would have separated end-of-input from final validation and delayed publication until a later hook succeeded. This explanation preserves the alternative's rationale without authorizing an extra hook.

<a id="candidate-signature-inventory-not-yet-selected"></a>
## Accepted signature inventory

`TextEncoding<E, S, D>` binds three ordinary generic type parameters: encoded value type E, encoding-state object type S, and decoding-state object type D. The `state` parameters below are runtime values of S or D, freshly created for each conversion. Separate state type parameters permit different concrete types but do not require them to differ. No associated-type declarations or new typestate mechanism are introduced. This accepted snapshot preserves the discussion; SPEC-11 owns the current normative signatures and execution rules.

For illustration, `TextEncoding<Utf8Text, Utf8EncodeState, Utf8DecodeState>` supplies three library types. `beginEncode` creates an instance of Utf8EncodeState; encode steps temporarily mutate that instance; finalization consumes it and returns an Utf8Text value. Decoding uses fresh instances of Utf8DecodeState. These example names are not additional predefined types.

```text
WITHIN beginEncode(this: Self) -> S | error<Allocation>

WITHIN encodeScalar(
    this: Self,
    mut state: S,
    scalar: u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}
) -> none | error<BadConversion, Allocation>

WITHIN finishEncode(this: Self, unique mut state: S)
    -> E | error<BadConversion, Allocation>

WITHIN beginDecode(this: Self, input: E)
    -> D | error<BadConversion, Allocation>

WITHIN decodeScalar(this: Self, mut state: D, input: E)
    -> u32 d{[0, 0xD7FF] | [0xE000, 0x10FFFF]}
       | none | error<BadConversion, Allocation>
```

The accepted contract uses temporary const access to the registration and decoded input, temporary mutable access to incremental state, and unique mutable state ownership at encoding finalization. The encoded source is supplied to each decoder step, so private state does not retain a temporary borrowed-input field. Encoding finalization may move owned output into the complete encoded result and clean remaining state under ordinary rules. Explicit `none` is the success value of a fallible encoding step and is distinct from a no-result callable. Fixed Allocation alternatives are explicitly declared in every allocator context, with conversion-visible exposure governed by the existing allocator/proof rules.

## Accepted state and input handling

- Encoded/encoding-state/decoding-state types use existing explicit protocol generics, without associated-type declarations.
- Decoder steps receive temporary const encoded-source access and temporary mutable progress state.
- Encoding state owns partial output until consuming finalization transfers a complete ordinary encoded value. Physical buffer construction uses ordinary representation code, not a new compiler-owned encoded aggregate.

## Remaining decisions and assembly

- P5-TEXT-10 is resolved: final decoding validation occurs in the step before returning none, with no separate decoding-finish hook.
- P5-TEXT-11 is resolved: hook scalars use the domain-refined u32 type above.
- P5-TEXT-12 is resolved: ordinary function access/lookup determines registration accessibility; existing lifetime and exactly-one rules determine eligibility.
- P5-TEXT-13 is resolved: protocol/type roles, method names, ownership/access, and error sums are accepted after generic-role clarification.
- Complete parser integration remains OPEN-PARSER-001 work. Other bridge/representation conversions remain under their owning open items.
- [SPEC-11](../../specification/11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) records ordinary lifetime/cleanup integration and representative conformance cases; no compiler tests were executed for this documentation-only iteration.

Accepting this focused contract does not close a broader canonical bridge or parser blocker or promote chapter readiness. The earlier generic-role uncertainty was clarified before final acceptance; the rejected sixth-hook alternative remains recorded above for traceability.
