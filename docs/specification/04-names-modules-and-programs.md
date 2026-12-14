# Names, Modules, and Programs

> Status: Implementable<br>
> Authority: Normative<br>
> Applies to: Common, Bridge, Toolchain<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — Phase 5 review<br>
> Open items: `OPEN-MODULE-003`, `OPEN-PACKAGE-001`, `OPEN-TOOLING-001`

## Purpose

Define name identity and lookup, visibility, module boundaries, build organization, program entry, and language-native tests.

## Scope

This chapter covers source-level namespaces and program composition. Modules have no language-level artifact format; package publication remains deferred where registered.

## Dependencies and owning references

- [Lexical Structure](02-lexical-structure.md) owns identifier forms.
- [Syntactic Grammar](03-syntactic-grammar.md) owns declaration syntax.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns resource and error behavior.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns host and ABI mappings.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

### Declaration order and local scope

Module-level declaration names are collected before declaration bodies are resolved. Their source file and textual order do not affect visibility: functions, methods, structs, and other module declarations may reference any declaration whose visibility permits access. Type members are likewise visible throughout their enclosing type declaration.

Local bindings are sequential. A new local becomes visible only after its complete declaration succeeds. Callable parameters are processed left-to-right; later parameter types and result types may reuse generic symbols introduced by earlier parameters, but an earlier parameter cannot refer to a symbol first introduced later.

An initializing declaration cannot read the binding it is creating:

```text
a: int = f(a) -- invalid: new a is not in scope in its initializer
```

Assignment does not create a binding and may read its pre-statement value:

```text
a = f(a) -- valid if existing a is initialized, readable, and assignable
```

Reading an existing but uninitialized binding remains invalid under definite-initialization rules.

### Declaration dependency cycles

Name resolution does not reject a module-level dependency group merely because it is cyclic. It resolves all visible names and reports each strongly connected dependency group to the semantic checks that own the declarations involved.

Mutually recursive callable references are permitted by name resolution. Callable-kind rules still require properties such as `MAPPING` totality to be established. Recursive type references are likewise permitted by name resolution; type and ownership rules decide whether they describe valid, finite, constructible values.

Interface-incorporation cycles, declaration-initializer cycles, unit-definition cycles, and other cycles requiring compile-time semantic evaluation are invalid unless the owning feature explicitly defines a valid recursive or fixed-point interpretation. Diagnostics must identify the dependency cycle and its participating declarations.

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

The `<...>` block after `entry` is the single authoritative contract for semantic environment values supplied by the host boundary. These values are not ordinary invocation arguments and are not redeclared in a separate adapter declaration.

Compiler tooling must expose a discoverable descriptor derived from each entry declaration. It includes the fully qualified entry name plus each environment value's name, type, ownership/access contract, and required guarantees; it also describes declared results, errors, and resources. Invocation supplies environment values by name. Missing, unknown, duplicate, type-incompatible, ownership-incompatible, or insufficiently guaranteed values require a configuration diagnostic before the entry body begins.

CLI front ends, embedding APIs, generated launchers, and other host mechanisms consume this derived descriptor. They may provide automatic mappings for supported host values. A custom semantic value may be established by host/runtime support or by representation code using ordinary semantic/representation bridge rules, but neither mechanism duplicates the entry contract. Exact external API and CLI spelling is deferred under `OPEN-TOOLING-001` and is not language syntax.

`entry` callables are top-level only. They cannot be called, passed, or referenced by ordinary semantic code; shared logic belongs in ordinary callables. Multiple entries may exist in one package.

Entry selection follows this priority:

1. an explicit tool invocation selection, written as fully qualified `module::entry`, overrides other choices;
2. otherwise, the package's declared default entry is selected;
3. otherwise, a package containing exactly one entry selects it implicitly;
4. otherwise, invocation requires an explicit selection and fails configuration validation when none is provided.

Package entry exposure uses a dedicated `entries` block:

```text
package server {
    app

    entries {
        default app::server
        app::old_server
    }
}
```

Each listed qualified name exposes that entry through the package. `default` marks the package default and also exposes that entry; at most one list item may be marked `default`.

Every listed target must resolve to an `entry` reachable through the package's module closure. Duplicate targets, inaccessible targets, missing targets, and targets that are not entry declarations require configuration diagnostics. Explicit selection may name only an entry exposed by the selected package. Without a default, one exposed entry is selected implicitly and multiple exposed entries require explicit selection. The same underlying entry may be exposed by more than one package.

Every package must contain exactly one non-empty `entries` block. A missing or empty block is a configuration diagnostic. Packages expose their host-facing surface only through entries listed in that block; reusable APIs remain public declarations of source modules. There is no separate `closed` package marker or non-invocable package form.

An entry may declare no result or ordinary result components. Host tooling derives the completion descriptor from that declaration and defines how those values map outward. Recoverable errors remain ordinary declared result alternatives. `crash` reports unrecoverable failure to the host invocation mechanism. Returning from an `entry` completes that semantic invocation path; it does not inherently terminate a process.

Missing or incompatible environment, result, recoverable-error, or crash mapping is a configuration error before invocation begins.

`entry` takes the place of ordinary visibility for the declaration: it is exposed externally as an execution path while remaining unavailable as an internal callable.

---

Related deferred item: [`OPEN-TOOLING-001`](appendices/open-items.md#open-tooling-001--external-entry-api-and-cli-spelling).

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

Project and package declarations reside in configuration files separate from module source. In each module file, place the single `module` declaration first, then all `use` declarations, then the module's other declarations. See [compilation units and file roots](03-syntactic-grammar.md#compilation-units-and-file-roots).

A `module` is a semantic language concept defining namespace/name resolution, the default module visibility boundary, and semantic dependencies:

```text
-- per file
module geometry
use math, advanced_math
```

A semantic module may span multiple files. Each contributing file must explicitly declare the module. Files with the same declared module name in the same source directory contribute to one module; same-name declarations in another directory identify another module. A directory may contain files declaring different modules.

A module's `use` declarations resolve project-local names through the project environment, independently of which package later builds the module. Project source locations expose modules for `use` and resolve collisions; they do not replace per-file module declarations.

Each project-local module alias has one project-wide import-exposure mode. Qualified exposure is the default. The project module table marks unqualified exposure with a leading `unqualified` modifier:

```text
modules {
    math = fundamental_math at "./dependencies/math"
    unqualified basics = standard_basics at "./dependencies/basics"
}
```

Every source `use` of an alias receives that project-wide behavior.

Qualified access through the project alias uses `::` and remains available in either mode, for example `math::Vector`. `::` is reserved for module qualification; `.` remains member and method access. Project module aliases must be unique.

Unqualified exposure additionally makes the used module's public declarations candidates for unqualified lookup. A declaration in the using module takes precedence over an imported candidate with the same name. When warning diagnostics are enabled, that shadowing requires a specific local-over-import warning; tool policy may promote warnings to errors.

When two unqualified imports expose the same name, the compiler emits a specific collision warning. Compilation may continue while that name is unused. An unqualified reference to the colliding name is ambiguous and requires an error diagnostic; qualified access through either project alias remains valid.

Imports are direct-only. If module A uses B and module C uses A, C does not receive B's names and must use B directly to name its declarations. B remains in the package's transitive compilation closure. A `use` does not implicitly re-export another module, and public signatures preserve each declaration's canonical module identity independently of project-local aliases.

The module `use` graph must be acyclic. A cycle among two or more modules, or a module using itself, requires a diagnostic identifying a cycle path. Runtime callable recursion remains independent of this module-graph rule.

### Scope lookup and overloads

Variable lookup selects the innermost lexical declaration. A local variable may shadow another variable from an outer scope. Callable parameters are variables in the callable body's outermost local scope and cannot be shadowed directly in that scope; a nested block may shadow them. Required warning diagnostics for permitted shadowing remain tool-policy controlled.

Same-scope duplicate names are invalid. Because all files contributing to one module share one module scope, a second declaration cannot reuse a module-level name merely by appearing in another file or using narrower visibility. A local variable may shadow a module declaration under the ordinary nested-scope rule.

Declarations inside any repeatable representation-dialect `foreign C` block also belong directly to this module scope. The block creates no nested scope or synthetic `C` namespace. Ordinary module aliases remain the only source of `::` qualification for those declarations.

Named callables and named `OPERATION`s form overload sets at module scope and as struct methods. Overload entries may share a name only when their signatures differ. A non-callable declaration cannot share that same-scope name with an overload set.

Struct fields and methods require explicit receiver access as `this.member` and `this.method()`. They do not participate in unqualified lookup inside a method. After lexical and same-module lookup, unqualified imported public declarations are considered under the collision rules above.

### Compilation and module artifacts

A module is a semantic namespace, dependency unit, and implementation-authority boundary represented by its contributing source files. It is not a package, publication unit, or language-level precompiled artifact.

A build compiles a selected package from its root modules and transitive source-module closure within the project environment. The language defines no separately distributable module interface/object format and no module-artifact compatibility or cross-compiler linkage contract.

An implementation may cache parsed, checked, lowered, or generated module data to improve build performance. Such cache artifacts are opaque implementation details. The compiler must validate their compiler version, target/profile, source identity, options, and dependency state before reuse; discarding them cannot change accepted programs or observable behavior.

A `package` is a build root over the semantic-module dependency graph. Its selected roots automatically include their transitive `use` closure:

```text
package renderer {
    rendering
    entries { rendering::run }
}
```

A package may be executable, library, internal component, local-only component, or potentially distributable; publication/version-management policy is not foundational language semantics.

Bridge implementation selection uses this same package/module closure. An implementation module must be a root or transitive dependency; project-table availability alone does not select it. [SPEC-11](11-representation-dialect-and-bridge.md#semanticrepresentation-bridge) requires exactly one matching implementation for every included bridge declaration, including unused declarations, and owns the missing/ambiguous implementation diagnostics. No separate bridge-selection configuration or usage-based completeness exemption is introduced.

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

Related open item: [`OPEN-PACKAGE-001`](appendices/open-items.md#open-package-001--publication-and-version-management).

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

```

In a separate configuration file, package tests cover the assembled package.

```text
package engine {
    rendering
    entries { rendering::run }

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

Related open item: [`OPEN-MODULE-003`](appendices/open-items.md#open-module-003--implementation-authority-beyond-modules).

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

Related open item: [`OPEN-MODULE-003`](appendices/open-items.md#open-module-003--implementation-authority-beyond-modules).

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

All authoritative source-map rows owned by this chapter are reconciled.
