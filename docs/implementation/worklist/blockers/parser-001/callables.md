# Parse callable signatures, bodies, and declarations without bodies

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Factor the common grammar for named callables, literals, and callable types. Cover callable kinds and resource bounds, methods and receivers, result lists, and `OPERATION` declarations. Place interface signatures, `compiler interface`, `compiler KIND`, and `compiler OPERATION` in their permitted declaration contexts.

## Check on paper

Use one kind in a declaration, literal, and type. Show how absence of a result differs from `-> none`. Distinguish a compiler-owned bodyless declaration from a signature-only interface member and an ordinary implementation.

[SPEC-03 · callable forms](../../../../specification/03-syntactic-grammar.md#callable-forms) · [SPEC-07 · compiler owned bodyless callables](../../../../specification/07-callables-effects-and-errors.md#compiler-owned-bodyless-callables) · [SPEC-09 · declared operations](../../../../specification/09-generics-operations-and-units.md#declared-operations)
