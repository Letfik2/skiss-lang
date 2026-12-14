# External entry API and CLI spelling

Deferred · [OPEN-TOOLING-001](../../../../specification/appendices/open-items.md#open-tooling-001--external-entry-api-and-cli-spelling) · [Grouped review](../README.md)

Entry descriptors, the package entry allowlist, and entry validation already have language contracts. The remaining choices need evidence from a toolchain implementation.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `TOOLING-001-01` | Tooling | Choose CLI entry selection | The package allowlist and qualified entry name already constrain selection. | Give scripts a stable invocation spelling. |
| `TOOLING-001-02` | Tooling | Choose CLI argument binding | The descriptor already requires named inputs and pre-entry validation. | Standardize how command arguments supply those names. |
| `TOOLING-001-03` | Tooling | Publish an embedding API | A host can consume the descriptor and supply validated values. | Share an invocation interface across embedders. |
| `TOOLING-001-04` | Tooling | Specify generated launcher behavior | A tool can derive a launcher from the same descriptor. | Make generated invocation predictable across tools. |
| `TOOLING-001-05` | Tooling | Map one host input type | A host or a bridge can establish the semantic value. | Standardize one encoding and its failure behavior. |
| `TOOLING-001-06` | Tooling | Map one completion outcome | The entry already declares results and errors. A crash reaches the host. | Give a particular host a stable convention for one result, error or crash. |

Use the same descriptor for every front end. Verify that an unknown input fails before the body runs. No front end needs to duplicate the entry declaration.

[SPEC-04 · program entry syntax and boundary](../../../../specification/04-names-modules-and-programs.md#program-entry-syntax-and-boundary)
