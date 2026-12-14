# Parse control flow and multi-result destinations

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Assemble blocks, bindings and assignments, invocation statements, returns, failure statements, and control flow. Place `is` and `in` refinement conditions, loop completion/break clauses, `switch`, and `match` in their established contexts.

## Check on paper

Use one mixed multi-result destination with `_` and one direct return forwarding a multi-result invocation. Reject chained assignment and tuple-like lists in ordinary expressions. The no-result requirement on a standalone invocation is checked against its selected callable.

[SPEC-03 · statements and control flow](../../../../specification/03-syntactic-grammar.md#statements-and-control-flow) · [SPEC-06 · statements](../../../../specification/06-expressions-and-execution.md#statements) · [OPEN-PARSER-002](../../../../specification/appendices/open-items.md#open-parser-002--parsing-ambiguities)
