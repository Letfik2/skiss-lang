# Mechanically checked proof syntax

Deferred · [OPEN-GUARANTEE-001](../../../../specification/appendices/open-items.md#open-guarantee-001--mechanically-checked-proof-syntax) · [Grouped review](../README.md)

Automatic establishment and project-authorized `by axiom` define the first-version guarantee contract. The restricted proof-block proposal records a possible extension.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `GUARANTEE-001-01` | Capability | Check equational steps | Automatic establishment covers recognized equalities. A project-authorized axiom can assert an exact supported law. | Verify an otherwise opaque rewrite without trusting the conclusion. |
| `GUARANTEE-001-02` | Capability | Check exhaustive finite cases | A program can branch over cases. That alone supplies no general proof certificate. | Establish one guarantee by checking coverage and every branch. |
| `GUARANTEE-001-03` | Capability | Check structural induction | Concrete evaluations cannot establish a law over every recursive value. | Verify a recursive law using checked base cases and decreasing steps. |

Start each trial with a supported guarantee the automatic checker misses. Compare against the warning and provenance of `by axiom`. Each proof form needs its own soundness, termination and cost rules. None grants arbitrary guarantee kinds.

[SPEC-09 · guarantees and laws](../../../../specification/09-generics-operations-and-units.md#guarantees-and-laws) · [Restricted proof-block proposal · questions required before inclusion](../../../../design/proposals/restricted-proof-blocks.md#questions-required-before-inclusion) · [Restricted proof-block proposal · inclusion criteria](../../../../design/proposals/restricted-proof-blocks.md#inclusion-criteria)
