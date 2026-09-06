# Language Documentation

This directory contains maintained documentation for the language, its design, and its implementation.

The documentation migration is complete through Phase 4; later phases will close implementation blockers and establish maintained authority. The versioned source documents remain preserved in [`archive/`](archive/), and [`migration_guide.md`](migration_guide.md) defines authority and process.

## Documentation sections

- `specification/` — the normative language specification, organized as one reference work across multiple chapter files;
- `design/` — non-normative design principles, rationale, and lightweight decision records;
- `implementation/` — compiler architecture, intermediate representations, lowering, runtime, and validation plans;
- `archive/` — preserved historical source documents.

Each section has its own index. A proposals directory is not planned initially. Significant choices use lightweight decision records under `design/decisions/`; ordinary clarifications can be made directly in the specification with an entry in its change log.

## Current status

Migration phases 0 through 4 are complete. All versioned source documents are preserved under [`archive/`](archive/), every authoritative source section is mapped to an exact maintained destination, and all 152 authoritative source units have been classified and normalized in Draft specification chapters. Semantic supersessions have decision records; unresolved and deferred behavior remains registered for Phase 5.

Migration registries are available from:

- [`specification/`](specification/) — specification authority, planned chapters, source coverage, terminology, and open items;
- [`design/`](design/) — non-normative design material and unresolved source conflicts;
- [`implementation/`](implementation/) — non-normative compiler documentation and specification blockers.

Until Draft chapters are reviewed and explicitly promoted, the latest archived sources remain the design basis:

- `archive/syntax_v2.md` for syntax and terminology;
- `archive/foundational_architecture_v5.md` for architecture and semantics, except where the later syntax document deliberately fills a gap or makes a newer semantic choice.

Conflicts must be resolved explicitly according to the rules in the migration guide. Earlier archived versions are historical context only.

## Completed migration phases

- **Phase 0 — Preserve sources:** complete. All seven versioned documents are preserved and discoverable in `archive/`; archived documents remain immutable migration evidence.
- **Phase 1 — Build indexes and registries:** complete. Every section in the two authoritative sources has one owning destination, terminology and open work are registered, and known implementation blockers are linked to their underlying open items.
- **Phase 2 — Create chapter skeletons:** complete. All eleven chapters declare purpose, scope, dependencies, applicability, planned sections, migration sources, and linked supporting references without introducing normative rules.
- **Phase 3 — Mechanical migration:** complete. All 152 authoritative H2–H4 sections, both meaningful source preambles, and chapter-1 migration rules have migrated destinations; syntax-v2 terminology is applied where explicitly settled, and remaining gaps stay linked to canonical open items.
- **Phase 4 — Reconcile and normalize:** complete. Each mapped unit is `Reconciled`, semantic conflicts have accepted decisions, maintained examples use current forms or are marked schematic, duplicate authority is replaced by owning-chapter links, and no `CONF-*` entry remains open. All chapters remain Draft.
