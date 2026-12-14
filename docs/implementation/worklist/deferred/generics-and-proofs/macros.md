# Source and AST macros

Deferred · [OPEN-META-002](../../../../specification/appendices/open-items.md#open-meta-002--source-and-ast-macros) · [Grouped review](../README.md)

Source or AST rewriting would extend the initial compile-time facilities to syntax generation.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `META-002-01` | Capability | Expand source-level syntax | External tools can generate ordinary source before compilation. | Provide integrated source expansion with defined name capture and diagnostics. |
| `META-002-02` | Capability | Transform parsed syntax trees | External tools can emit complete declarations. Ordinary compile-time evaluation cannot rewrite a parsed program. | Transform structured syntax with compiler context and source locations. |

Require one example where a function, generic declaration or external generator fails. Each choice must define expansion order, hygiene and limits.

[SPEC-09 · compile time evaluation and metaprogramming](../../../../specification/09-generics-operations-and-units.md#compile-time-evaluation-and-metaprogramming)
