# Language Documentation

This directory will contain the maintained documentation for the language, its design, and its implementation.

The documentation is being migrated from the versioned source documents preserved in [`archive/`](archive/). During migration, [`migration_guide.md`](migration_guide.md) defines the authority rules, target structure, and migration process.

## Planned sections

- `specification/` — the normative language specification, organized as one reference work across multiple chapter files;
- `design/` — non-normative design principles, rationale, and lightweight decision records;
- `implementation/` — compiler architecture, intermediate representations, lowering, runtime, and validation plans;
- `archive/` — preserved historical source documents.

Each section will receive its own `README.md` when it is created. A proposals directory is not planned initially. Significant future choices can use lightweight decision records under `design/decisions/`; ordinary clarifications can be made directly in the specification with an entry in its change log.

## Current status

Migration has started, but the new specification chapters have not yet been created. Until content is migrated and explicitly marked otherwise, the latest archived sources remain the design basis:

- `archive/syntax_v2.md` for syntax and terminology;
- `archive/foundational_architecture_v5.md` for architecture and semantics, except where the later syntax document deliberately fills a gap or makes a newer semantic choice.

Conflicts must be resolved explicitly according to the rules in the migration guide. Earlier archived versions are historical context only.
