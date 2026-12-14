# Attach ownership, registration, and allocator forms

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Integrate access and ownership modifiers, `move`, `copy`, `share`, and `release` with their declaration, expression, or statement contexts. Add the established `register` declaration, allocator protocol and fallback forms, named and anonymous allocator contexts, postfix selection, and task allocator sources.

## Check on paper

Trace a named registration and an anonymous allocator block. Check where `@` attaches to an expression or task, and why an allocator annotation on an ordinary callable declaration has no production.

[SPEC-03 · ownership and allocator forms](../../../../specification/03-syntactic-grammar.md#ownership-and-allocator-forms) · [SPEC-08 · ownership access and rebindability syntax](../../../../specification/08-ownership-lifetimes-and-state.md#ownership-access-and-rebindability-syntax) · [SPEC-08 · allocator context syntax](../../../../specification/08-ownership-lifetimes-and-state.md#allocator-context-syntax)
