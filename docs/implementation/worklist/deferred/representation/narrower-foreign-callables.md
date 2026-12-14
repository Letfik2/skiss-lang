# Narrower foreign callable contracts

Deferred · [OPEN-FOREIGN-001](../../../../specification/appendices/open-items.md#open-foreign-001--narrower-foreign-callable-contracts) · [Grouped review](../README.md)

Direct C bindings require an explicit `BEYOND` contract. A wrapper inherits the effect of calling the binding.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `FOREIGN-001-01` | Capability | Permit a trusted direct C binding in a `WITHIN` call graph | A `BEYOND<...>` binding can narrow resource effects. A wrapper still inherits the callable kind. | Reuse a foreign routine that only mutates permitted caller state. |
| `FOREIGN-001-02` | Capability | Permit a trusted direct C binding in a `MAPPING` call graph | A mapping can compute in Skiss or receive previously computed data. It cannot call even a resource-restricted binding. | Reuse a foreign calculation under the full mapping contract. |

For each kind require a way to audit the uninspectable implementation, including callbacks, hidden state and retained access. A header signature alone cannot establish the promise. Test a routine that looks pure but consults external state.

[SPEC-07 · trusted boundary and fundamental resources](../../../../specification/07-callables-effects-and-errors.md#trusted-boundary-and-fundamental-resources) · [C ABI foreign bindings](../../../../design/decisions/c-abi-foreign-bindings.md)
