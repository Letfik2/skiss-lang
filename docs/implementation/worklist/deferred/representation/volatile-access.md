# Volatile access

Deferred · [OPEN-REPRESENTATION-008](../../../../specification/appendices/open-items.md#open-representation-008--volatile-access) · [Grouped review](../README.md)

Volatile access is deferred for device or foreign memory. The current foreign adapter and layout rules grant no volatile access.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `REPRESENTATION-008-01` | Capability | Perform one volatile load | Call a typed C helper for a device read. An ordinary load has no volatile guarantee. | Require an observable read of a specified width in representation code. |
| `REPRESENTATION-008-02` | Capability | Perform one volatile store | Use a typed C helper for the write. A layout declaration grants no device access. | Require an observable write without an unintended read. |
| `REPRESENTATION-008-03` | Capability | Order device accesses | An external API can encapsulate a device-specific ordering sequence. | Specify an ordering obligation for one target profile. |

State the authorized address source, width, alignment and observable ordering for each operation. Test a read with side effects and a write-only register separately. Neither volatile access nor a memory region establishes atomicity.

[SPEC-11 · type system distinction](../../../../specification/11-representation-dialect-and-bridge.md#type-system-distinction) · [SPEC-11 · sealed abi carriers and semantic memory access](../../../../specification/11-representation-dialect-and-bridge.md#sealed-abi-carriers-and-semantic-memory-access)
