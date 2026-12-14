# Match bridge declarations to implementations

[Subsections](README.md) · [OPEN-BRIDGE-001](../../../../specification/appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment)

Integrate `.skiss` contracts and explicitly linked `.rskiss` implementations with qualification, visibility, overloads, generic matching, and mirrored semantic-facing signatures. Include nested method names relative to the paired owner and distinguish method calls from free-function calls.

## Check on paper

Reuse the package-selection cases already in SPEC-11. One matching implementation in the package closure satisfies a declaration. A module merely listed in the project contributes no candidate. Missing or competing matches are errors even for unused declarations.

[SPEC-11 · semantic/representation bridge](../../../../specification/11-representation-dialect-and-bridge.md#semanticrepresentation-bridge) · [SPEC-04 · scope lookup and overloads](../../../../specification/04-names-modules-and-programs.md#scope-lookup-and-overloads) · [Bridge declaration pairing](../../../../design/decisions/bridge-declaration-pairing.md) · [Nested bridge declarations](../../../../design/decisions/nested-bridge-callable-declarations.md)
