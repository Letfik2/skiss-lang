# Integrate representation, foreign, and bridge syntax

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Connect the representation root to ordered layouts, `foreign C` blocks, header-derived qualified C names and type-names, and the accepted adapter operations. Reuse ordinary call/member productions for region construction and layout queries. Connect the two dialect roots to their respective bridge declaration prefixes, paired structs, and nested methods.

## Check on paper

Trace an ordinary bridge body, a signature-only exposed member, and a foreign adapter using explicit `to`. Check where semantic-only types, C-local carriers, or a representation-only declaration are rejected by syntax or static rules. Use the feature subsections for conversion, lifecycle, and access contracts.

[SPEC-03 · representation and bridge forms](../../../../specification/03-syntactic-grammar.md#representation-and-bridge-forms) · [Match bridge declarations to implementations](../bridge-001/pairing.md) · [Bind region construction to the adopting provider](../representation-002/adoption.md) · [Derive ordered layout and check packed access](../representation-003/ordered-storage.md)
