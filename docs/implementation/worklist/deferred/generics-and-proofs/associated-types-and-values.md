# Associated types and values

Deferred · [OPEN-GENERIC-002](../../../../specification/appendices/open-items.md#open-generic-002--associated-types-and-values) · [Grouped review](../README.md)

The initial generic system uses explicit parameters. Associated types or values are recorded as a possible simplification.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `GENERIC-002-01` | Capability | Associate a type with an implementation | Explicit parameters already bind the encoding and decoding states in `TextEncoding<E, S, D>`. Registration selects through E. | Let generic callers refer to a determined type without threading another parameter through every layer. |
| `GENERIC-002-02` | Capability | Associate a value with an implementation | An explicit generic value already represents a fixed extent. | Refer to a value determined by an implementation without passing it separately. |

Compare two registrations accessible for the same E. Associated members alone cannot settle registration ambiguity. See [codec selection](../../../../specification/11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution).

[SPEC-09 · generic semantics and scope](../../../../specification/09-generics-operations-and-units.md#generic-semantics-and-scope) · [SPEC-09 · generic semantic values](../../../../specification/09-generics-operations-and-units.md#generic-semantic-values)
