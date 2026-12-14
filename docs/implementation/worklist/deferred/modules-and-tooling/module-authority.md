# Implementation authority beyond modules

Deferred · [OPEN-MODULE-003](../../../../specification/appendices/open-items.md#open-module-003--implementation-authority-beyond-modules) · [Grouped review](../README.md)

The module is the existing boundary for `internal` access. The recorded question is whether any implementation needs authority shared across multiple modules.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `MODULE-003-01` | Capability | Share implementation authority across selected modules | Keep privileged code in one module and expose narrow public operations. `internal` protects hidden capabilities there. | Let separately maintained modules cooperate on private implementation details. |

Require an example where a public wrapper would leak authority or force an unacceptable module boundary. Check an unrelated client and a transitive importer.

[SPEC-04 · visibility and implementation authority](../../../../specification/04-names-modules-and-programs.md#visibility-and-implementation-authority)
