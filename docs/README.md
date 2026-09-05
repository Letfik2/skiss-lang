# Language Documentation

This directory contains maintained documentation for the language, its design, and its implementation.

The documentation is being migrated from the versioned source documents preserved in [`archive/`](archive/). During migration, [`migration_guide.md`](migration_guide.md) defines the authority rules, target structure, and migration process.

## Planned sections

- `specification/` — the normative language specification, organized as one reference work across multiple chapter files;
- `design/` — non-normative design principles, rationale, and lightweight decision records;
- `implementation/` — compiler architecture, intermediate representations, lowering, runtime, and validation plans;
- `archive/` — preserved historical source documents.

Each section will receive its own `README.md` when it is created. A proposals directory is not planned initially. Significant future choices can use lightweight decision records under `design/decisions/`; ordinary clarifications can be made directly in the specification with an entry in its change log.

## Current status

Migration phases 0 through 3 are complete. All versioned source documents are preserved under [`archive/`](archive/), every authoritative source section is mapped to exact maintained destination, and mechanically migrated rules and explanations now appear in Draft specification chapters. Reconciliation and normalization begin in phase 4 and have not started.

Migration registries are available from:

- [`specification/`](specification/) — specification authority, planned chapters, source coverage, terminology, and open items;
- [`design/`](design/) — non-normative design material and unresolved source conflicts;
- [`implementation/`](implementation/) — non-normative compiler documentation and specification blockers.

Until content is migrated, reviewed, and explicitly marked otherwise, the latest archived sources remain the design basis:

- `archive/syntax_v2.md` for syntax and terminology;
- `archive/foundational_architecture_v5.md` for architecture and semantics, except where the later syntax document deliberately fills a gap or makes a newer semantic choice.

Conflicts must be resolved explicitly according to the rules in the migration guide. Earlier archived versions are historical context only.

## Completed migration phases

- **Phase 0 — Preserve sources:** complete. All seven versioned documents are preserved and discoverable in `archive/`; archived documents remain immutable migration evidence.
- **Phase 1 — Build indexes and registries:** complete. Every section in the two authoritative sources has one owning destination, terminology and open work are registered, and known implementation blockers are linked to their underlying open items.
- **Phase 2 — Create chapter skeletons:** complete. All eleven chapters declare purpose, scope, dependencies, applicability, planned sections, migration sources, and linked supporting references without introducing normative rules.
- **Phase 3 — Mechanical migration:** complete. All 152 authoritative H2–H4 sections, both meaningful source preambles, and chapter-1 migration rules have migrated destinations; syntax-v2 terminology is applied where explicitly settled, and remaining gaps stay linked to canonical open items.
