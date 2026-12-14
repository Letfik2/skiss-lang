# Assemble expression precedence and postfix forms

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Write the expression productions using the operator table for precedence and associativity. Include invocation, method/member access, indexing, conversion, ownership expressions, and established error-handling forms. Connect delimiters and structural symbols to the type and statement productions that consume them.

## Check on paper

Derive the recorded groupings for `-2 ^ 2` and `try value to Target`. Check that assignment and manifest declaration belong to statements, and that the grammar gives a comma-separated result list no general expression form.

[SPEC-03 · expressions](../../../../specification/03-syntactic-grammar.md#expressions) · [SPEC-06 · operators](../../../../specification/06-expressions-and-execution.md#operators) · [SPEC-06 · type conversions](../../../../specification/06-expressions-and-execution.md#type-conversions)
