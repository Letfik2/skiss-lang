# Language Design

This directory contains non-normative design principles, rationale, and decision records. Design material explains why language rules exist; it does not override the maintained specification or authoritative migration sources.

Current contents:

- [`principles.md`](principles.md) — reconciled non-normative language principles and rationale;
- [`decisions/`](decisions/README.md) — accepted semantic reconciliation decisions;
- [`proposals/bridge-callable-declarations.md`](proposals/bridge-callable-declarations.md) — selected nested declaration layout and unresolved signature/mapping alternatives;
- [`proposals/bridge-component-bindings.md`](proposals/bridge-component-bindings.md) — selected direct/named bindings, explicit semantic signatures, and bridge-local result construction in ordinary function implementations under DEC-BRIDGE-011; declaration productions and conversions remain open;
- [`proposals/text-encoding-protocol.md`](proposals/text-encoding-protocol.md) — accepted TextEncoding signature discussion and alternatives; SPEC-11 owns the canonical contract;
- [`proposals/abi-interop-architecture.md`](proposals/abi-interop-architecture.md) — active provisional architecture for ABI profiles, opaque carriers, and semantic adapters;
- [`proposals/bit-sequence-storage.md`](proposals/bit-sequence-storage.md) — deferred direction for nonnumeric native sub-byte fields;
- [`proposals/restricted-proof-blocks.md`](proposals/restricted-proof-blocks.md) — deferred bounded proposal for mechanically checked guarantee proofs;
- [`conflicts.md`](conflicts.md) — unresolved semantic conflicts between authoritative migration sources; currently empty.

Focused rationale notes and decision records are added when alternatives and consequences require them. Routine syntax drift and already-settled reconciliation do not require decision records.
