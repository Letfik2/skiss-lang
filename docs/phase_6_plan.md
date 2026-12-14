# Phase 6 validation plan

## Purpose, scope, and depth

**Purpose:** Define how Phase 6 will validate the Skiss language specification and establish confidence that it is coherent, implementable, testable, and practical to use.

**Scope:** Cover validation objectives, coverage, methodology, examples, tooling, cross-feature interactions, practical usability, deferred features, handling of discoveries, and completion criteria. Include how validation work is organized and recorded. Exclude performing the validation itself, implementing the compiler, and executing Phase 7.

**Depth:** Produce a standalone, actionable workflow detailed enough to begin Phase 6 without another planning exercise. Settle what to validate, how thoroughly, how to construct and assess cases, how to handle findings, and what constitutes completion. Resolve questions during planning wherever possible. Leave individual validation cases, evidence-dependent language decisions, and implementation details for execution. Let the work sequence emerge from our decisions.

## Reading guide

Behavior and design describes what validation must establish. Work sequence describes how to carry it out.

## Behavior and design

### Validation objectives

#### Correctness

Across the full documented baseline, derive expected outcomes from the normative rules. Validation must establish that:

- The rules distinguish valid programs from invalid ones.
- Required behavior follows unambiguously from the rules.
- Grammar, terminology, and semantics agree.
- Rules yield consistent results when combined.
- The specification defines required observable behavior, including failure and cleanup.
- Readers can distinguish deliberate implementation freedom from gaps in the specification.
- Required behavior can be expressed as conformance tests.

#### Expressiveness

Validation must establish whether the documented baseline can express the programs and programming patterns Skiss is intended to support. Start from the programming task and identify any unavailable capabilities, unintended workarounds, or assumptions outside the specification that a solution requires.

#### Ergonomics

Validation must assess the effort and understanding needed to write, read, modify, and maintain working solutions. Distinguish complexity inherent in the task from complexity introduced by Skiss. Weigh the burden of explicit code against its benefits for readability, safety, and predictability.

#### Composability

Validation must assess whether features remain useful and predictable when combined. Look for unexpected restrictions, special cases, lost guarantees, and incompatible programming patterns. Distinguish intentional limitations from accidental interactions.

#### Clarity of choice

Validation must assess whether routine local tasks generally have one obvious, straightforward solution. Compare ways to express the same intent. Check whether programmers can recognize the appropriate approach, whether it is the easiest to use, and whether less suitable approaches require deliberate effort.

Identify interchangeable alternatives and examine what purpose each serves. Meaningful differences in ownership, performance, safety, or semantics can justify distinct approaches. This objective excludes whole-program architectural choices.

#### Design value

Validation must assess whether each feature justifies the complexity it introduces. Identify the problem it solves, why that problem matters, and what the feature offers over existing mechanisms. Weigh those benefits against conceptual and syntactic complexity, interactions with other features, and implementation and maintenance costs.

Assess necessity separately from frequency of use. A feature may be essential even if it serves a narrow use case. For example, an external program may require a calling convention that no other mechanism can express. Consider what would become impossible without the feature. An unfavorable assessment identifies a candidate for reconsideration and does not authorize removal or redesign.

## Work sequence
