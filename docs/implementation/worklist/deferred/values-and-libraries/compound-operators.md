# Compound and in-place operators

Deferred · [OPEN-OPERATOR-001](../../../../specification/appendices/open-items.md#open-operator-001--compound-and-in-place-operators) · [Grouped review](../README.md)

The ordinary operator inventory and assignment rules are the starting point. `+=` is a recorded example of an unselected compound spelling.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `OPERATOR-001-01` | Syntax | Compound assignment for one binary operation | For a simple mutable binding, `x = x + y` expresses the update. Save effectful indices separately to avoid repeating work. | Evaluate the destination once with ordinary assignment commit rules. |
| `OPERATOR-001-02` | Capability | Dispatch a dedicated in-place operation | A mutating method can already update storage. Ordinary assignment does not select a distinct mutation hook. | Allow generic update dispatch for values that cannot be copied or replaced cheaply. |

Vote separately for each spelling, such as `+=` or `-=`. Check a computed index and a failing right operand. Define partial mutation on failure for a dedicated hook. A shorter assignment alone need not introduce such a hook.

[SPEC-06 · evaluation order and assignment commit](../../../../specification/06-expressions-and-execution.md#evaluation-order-and-assignment-commit) · [SPEC-09 · operators](../../../../specification/09-generics-operations-and-units.md#operators)
