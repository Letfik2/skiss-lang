# Names, Modules, and Programs

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-NAME-001`, `OPEN-MODULE-001`, `OPEN-MODULE-002`, `OPEN-MODULE-003`, `OPEN-PACKAGE-001`, `OPEN-ENTRY-001`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

## Purpose

Define name identity and lookup, visibility, module boundaries, build organization, program entry, and language-native tests.

## Scope

This chapter covers source-level namespaces and program composition. Compiler artifact formats and package publication remain deferred where registered.

## Dependencies and owning references

- [Lexical Structure](02-lexical-structure.md) owns identifier forms.
- [Syntactic Grammar](03-syntactic-grammar.md) owns declaration syntax.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns resource and error behavior.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns host and ABI mappings.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-visibility-access-001"></a>
### Visibility-limited access syntax

Mutability can be limited to an authority narrower than read visibility using a `<visibility>` parameter:

```text
public mut position: Point           -- public read/write
public mut<module> position: Point   -- public read, module-only write
public mut<private> position: Point  -- public read, private write
mut<private> state: State            -- module read, private write
```

Mutation authority must be equal to or narrower than visibility; for example, `private mut<module>` is invalid.

---

<a id="migrated-src-syn-entry-001"></a>
### Program-entry syntax and boundary

`entry` modifies an ordinary callable kind to mark a valid root of semantic execution:

```text
entry<allocator: Allocator> BEYOND<network> server() @allocator {
    ...
}
```

The `<...>` block after `entry` declares the semantic environment supplied by the host boundary. These values are not ordinary invocation arguments; the representation/host bridge is responsible for establishing them. Exact CLI, OS, ABI, and other host mappings are deferred to the representation boundary.

`entry` callables are top-level only. They cannot be called, passed, or referenced by ordinary semantic code; shared logic belongs in ordinary callables. Multiple entries may exist in one package.

Returning from an `entry` exits that semantic execution path back to the host boundary; it does not inherently terminate a process.

`entry` takes the place of ordinary visibility for the declaration: it is exposed externally as an execution path while remaining unavailable as an internal callable.

---

Related open items: [`OPEN-ENTRY-001`](appendices/open-items.md#open-entry-001--host-entry-environment-mappings).

<a id="migrated-src-syn-visibility-001"></a>
### Visibility syntax

There are three states of visibility, modified through two keywords:
```
public     -- externally visible
<nothing>  -- module/internal visibility — default
private    -- defining entity only
```

---

<a id="migrated-src-syn-module-001"></a>
### Projects, packages, and modules

A `module` is a semantic language concept defining namespace/name resolution, the default module visibility boundary, and semantic dependencies:

```text
-- per file
module geometry
use math, advanced_math
```

A semantic module may span multiple files. Each contributing file must explicitly declare the module. Files with the same declared module name in the same source directory contribute to one module; same-name declarations in another directory identify another module. A directory may contain files declaring different modules.

A module's `use` declarations resolve project-local names through the project environment, independently of which package later builds the module. Project source locations expose modules for `use` and resolve collisions; they do not replace per-file module declarations.

A `package` is a build root over the semantic-module dependency graph. Its selected roots automatically include their transitive `use` closure:

```text
package renderer {
    rendering
}
```

A package may be executable, library, internal component, local-only component, or potentially distributable; publication/version-management policy is not foundational language semantics.

A `project` establishes the development/build environment in which modules and packages resolve. Its module table binds a project-local module name to one exact declared semantic module at a source location:

```text
project GameEngine {
    packages {
        engine
        editor
        tools
    }

    modules {
        math = fundamental_math at "./dependencies/math"
        geometry = simple_geometry at "./geometry"
        rendering = gpu_rendering at "./rendering"
        scene = gpu_scenes at "./scene"
        editor_ui at "./editor"
    }
}
```

The binding shape is:

```text
project_local_name = declared_module_name at source_location
```

When the project-local and declared names match, the left-hand alias may be omitted:

```text
editor_ui at "./editor"
```

For example, `math = fundamental_math at "./dependencies/math"` expects the selected source directory to contain declarations belonging to `module fundamental_math`, while semantic source in this project refers to it through `use math`.

This keeps semantic source resolution stable across packages while allowing the project to resolve collisions and local/external module locations. Exact package publication, versioning, and broader package-manager behavior remain deferred.

Conceptually:

```text
Project
|- Package A -> semantic-module closure
|- Package B -> semantic-module closure
`- semantic module graph
```


---

Related open items: [`OPEN-MODULE-001`](appendices/open-items.md#open-module-001--name-lookup-and-use-resolution), [`OPEN-PACKAGE-001`](appendices/open-items.md#open-package-001--publication-and-version-management).

<a id="migrated-src-syn-testing-001"></a>
### Test declaration syntax

Tests can be added to a callable or type for unit tests. A `module` can declare internal integration tests, with internal visibility. `package` and `project` can declare their own integration test files to test the module functionality, without internal visibility.

Testing mainly uses the `test` keyword for declarations, and fail if they crash, through e.g. `assert`, and succeed otherwise. Tests use ordinary language constructs; no special test assertion language.

Example:
```
-- Declaration-associated tests give the compiler precise dependency information.
test distance {
    assert distance(a, a) == 0
}
test Point {
    ...
}

-- Module tests cover semantic-module behavior.
test module {
    ...
}

-- Package tests cover the assembled package.
package engine {
    rendering

    tests {
        engine_tests
    }
}

-- Project tests cover interactions/configuration across packages.
project GameEngine {
    ...

    tests {
        integration_tests
    }
}
```

Tests are omitted from ordinary artifacts per default.

---

<a id="migrated-src-arch-visibility-modules-001"></a>
### Visibility and implementation authority

Visibility answers **who may establish access** to a declaration or member. It is separate from access state, which answers **what that authority may do**.

The useful conceptual visibility levels are:
- **public** — accessible to ordinary external clients;
- **internal** — accessible within a declared implementation-authority group but hidden from external clients;
- **private** — accessible only to the defining semantic entity.

`public` is effectively necessary for exposed APIs. `internal` has a demonstrated semantic need: it provides the compiler-enforced implementation authority boundary required to protect hidden representation and external-resource capabilities from being bypassed by ordinary client code.

`private` currently appears useful for tighter local encapsulation and reducing accidental coupling, but no foundational soundness requirement for it has yet been established. That distinction should remain explicit when the feature set is revisited.

Traditional inheritance-oriented meanings of `protected` are not relevant because the language does not use state/class inheritance. The required concept is implementation-group visibility, regardless of the eventual keyword chosen for it.

Related open items: [`OPEN-MODULE-001`](appendices/open-items.md#open-module-001--name-lookup-and-use-resolution), [`OPEN-MODULE-003`](appendices/open-items.md#open-module-003--implementation-authority-beyond-modules).

<a id="migrated-src-arch-visibility-access-001"></a>
### Visibility and access are orthogonal

A member may expose broader const access than mutable access. Conceptually, a field may permit:
```
read visibility:     public
mutation visibility: internal
```
so clients can inspect the semantic value directly while only implementation code can mutate it.

Likewise:
```
read visibility:     internal
mutation visibility: private
```
would permit the wider implementation group to inspect a field while reserving mutation to the defining entity.

This avoids requiring trivial getter methods merely to express read-only public access, and preserves the existing const-access/`mut`-access model rather than encoding mutability into special visibility keywords.

<a id="migrated-src-arch-module-groups-001"></a>
### Module authority and physical organization

A module is a semantic namespace and the initial implementation-authority boundary for internal visibility. Membership requires each file's explicit `module` declaration; directory identity scopes merging of same-name declarations as defined above.

The language should distinguish several concepts that many systems conflate:
```
semantic grouping / namespace
implementation authority
physical source organization
compilation / distribution / versioning unit
```

These may align by convention, but they are not semantically identical.

In particular, "this collection of declarations forms one idea or implementation subsystem" is distinct from "these sources are compiled, versioned, and published together". A package/artifact/build unit may contain several modules, and module boundaries should not be defined merely by which files happen to be packaged together.

Module authority remains distinct in concept from packaging and physical source organization. A future authority group spanning modules is unavailable and tracked separately.

Syntax v2 settles current module, package, and project declaration forms. Name lookup, linkage, separate compilation, and broader authority groups remain linked open work.

---

Related open items: [`OPEN-MODULE-001`](appendices/open-items.md#open-module-001--name-lookup-and-use-resolution), [`OPEN-MODULE-002`](appendices/open-items.md#open-module-002--linkage-separate-compilation-and-build-artifacts), [`OPEN-MODULE-003`](appendices/open-items.md#open-module-003--implementation-authority-beyond-modules).

<a id="migrated-src-arch-native-testing-001"></a>
### Native Testing and Compiler Verification

Testing is a native part of the language/toolchain rather than an unrelated external convention.

Tests and test suites should be able to associate explicitly with semantic declarations such as callables, types, and modules. Conceptually:
```
test f {
    assert f(0) == 0
    assert f(2) == 4
}
```
or a named test/suite may attach to the same callable or type.

The compiler/toolchain can track these associations and dependency relationships so relevant tests may be selected automatically when the declaration or something it depends upon changes. Full explicit test runs remain available when desired.

Tests should use ordinary language expressions and assertions wherever possible rather than introducing a separate test expression language. Test declarations are omitted from ordinary program artifacts unless explicitly requested.

<a id="migrated-src-arch-tests-guarantees-001"></a>
### Tests versus guarantees

Passing tests do not establish universal semantic guarantees that the compiler may assume for correctness. A finite test of `f(5)` is evidence about that execution, not proof of a property for every valid input.

Compiler verification remains authoritative for guarantees used by compilation. Semantic guarantees must continue to be established through the language's static reasoning, checks, trusted contracts, or future proof mechanisms.

Testing instead complements verification by searching for regressions, mistakes, and counterexamples and by encoding programmer intent not already captured by the type system.

<a id="migrated-src-arch-semantic-reuse-001"></a>
### Reuse of semantic information

The testing system should deliberately reuse the same compiler-known semantic information used for compilation and verification.

Useful sources include:
- value domains and their boundaries;
- callable kinds and explicit state/resource dependencies;
- possible error domains;
- typestates and legal state transitions;
- ownership/access requirements;
- established semantic guarantees and laws;
- unit/dimension relationships;
- other compiler-understood constraints.

This information can drive generated test cases, boundary testing, fuzzing, property tests, legal operation-sequence generation, and improved diagnostics.

A property test may use the same mathematical statement as a semantic law, but the roles remain distinct: testing samples or searches for counterexamples, while a compiler-trusted law must actually be established before optimization may rely on it.

The architecture should therefore invest in making semantic information reusable across compilation, verification, testing, fuzzing, diagnostics, and optimization rather than building each subsystem around independent duplicate descriptions.

---

## Migration state

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
