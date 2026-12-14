# Publication and version management

Deferred · [OPEN-PACKAGE-001](../../../../specification/appendices/open-items.md#open-package-001--publication-and-version-management) · [Grouped review](../README.md)

Project-local package roots and module resolution already define which sources participate in a build. This item concerns distributing packages.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `PACKAGE-001-01` | Tooling | Publish a package artifact | Projects can exchange a source tree and configure a local package root. | Define a reproducible distributable unit. |
| `PACKAGE-001-02` | Tooling | Retrieve a dependency | A caller can supply a local tree manually. | Automate obtaining a specified artifact without requiring a version solver. |
| `PACKAGE-001-03` | Tooling | Resolve version constraints | Local roots already select concrete sources. | Choose compatible revisions across a dependency graph. |
| `PACKAGE-001-04` | Tooling | Record exact dependency selections | Projects can retain the selected source trees. | Replay an agreed selection even when new versions appear. |

Try two projects requiring different revisions. Keep distribution policy separate from module lookup inside a selected tree.

[SPEC-04 · projects packages and modules](../../../../specification/04-names-modules-and-programs.md#projects-packages-and-modules)
