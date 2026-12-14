# Aggregate state guarantees over fields

Deferred · [OPEN-STATE-001](../../../../specification/appendices/open-items.md#open-state-001--aggregate-state-guarantees-over-fields) · [Grouped review](../README.md)

Field initialization and typestate are established. The missing relationship concerns an outer aggregate’s state guarantees.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `STATE-001-01` | Capability | Establish an outer state from fully initialized field states | Composition preserves each field’s typestate. A method can check fields locally, but promotion only changes lookup. | Reuse a verified relationship across methods. |
| `STATE-001-02` | Capability | Describe partial construction through an outer state | Initialization checks already prevent reading missing fields. Construction can keep intermediate values local. | Expose which fields are usable during staged construction. |
| `STATE-001-03` | Capability | Derive an outer guarantee from a field property | A local check can establish a property at the point of use. | Carry a fact such as a bounded field value through an aggregate contract. |
| `STATE-001-04` | Capability | Refine a field from an explicit outer-state contract | Code can inspect the field itself. An outer label gives no automatic field fact. | Let a method rely on a declared implication without inferring the outer state. |

For each relationship, require establishment and invalidation rules together. Try moving one of two ready fields out, mutating through an alias and failing during construction. No state may manufacture initialization or ownership.

[SPEC-05 · struct and typestate syntax](../../../../specification/05-types-and-static-semantics.md#struct-and-typestate-syntax) · [SPEC-08 · state refinement](../../../../specification/08-ownership-lifetimes-and-state.md#state-refinement)
