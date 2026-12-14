# Start a source file and end a statement

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Define the compilation-unit and source-file roots for `.skiss` and `.rskiss`, including where module, `use`, package, project, and entry declarations fit. Connect the roots to SPEC-02’s established tokens, identifiers, literal forms, comments, and significant newlines.

## Check on paper

Trace a complete declaration at a newline and an expression continued across one. Check a block-comment newline and a dialect-specific declaration at the wrong root. Keep the accepted file-selection and literal rules.

[SPEC-03 · grammar status and notation](../../../../specification/03-syntactic-grammar.md#grammar-status-and-notation) · [SPEC-02 · statement and newline termination](../../../../specification/02-lexical-structure.md#statement-and-newline-termination) · [SPEC-04 · projects packages and modules](../../../../specification/04-names-modules-and-programs.md#projects-packages-and-modules)
