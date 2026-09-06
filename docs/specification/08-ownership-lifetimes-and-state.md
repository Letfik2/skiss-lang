# Ownership, Lifetimes, and State

> Status: Draft<br>
> Authority: Normative<br>
> Applies to: Common, Bridge<br>
> Last reconciled from: syntax v2 and foundational architecture v5 — phase 4 reconciliation complete; see source map<br>
> Open items: `OPEN-SCOPE-001`, `OPEN-EXEC-002`, `OPEN-EXEC-003`, `OPEN-OWNERSHIP-001`, `OPEN-OWNERSHIP-002`, `OPEN-OWNERSHIP-003`, `OPEN-OWNERSHIP-004`, `OPEN-STATE-001`, `OPEN-ALLOCATOR-001`, `OPEN-ALLOCATOR-002`, `OPEN-BRIDGE-002`, `OPEN-CONCURRENCY-003`, `OPEN-EXEC-004`

Phase 4 reconciled and normalized all authoritative material assigned to this chapter. Open items remain unavailable or unresolved until later phases.

## Purpose

Define binding and value state, ownership authority, access, lifetimes, allocator regions, refinement, and deterministic cleanup.

## Scope

This chapter defines static and dynamic ownership behavior shared across values. Task-specific transfer and cross-dialect transfer remain detailed in their owning chapters.

## Dependencies and owning references

- [Syntactic Grammar](03-syntactic-grammar.md) owns ownership and allocator syntax.
- [Types and Static Semantics](05-types-and-static-semantics.md) owns declared types and states.
- [Expressions and Execution](06-expressions-and-execution.md) owns sequencing and exit paths.
- [Callables, Effects, and Errors](07-callables-effects-and-errors.md) owns callable effect and failure boundaries.
- [Concurrency](10-concurrency.md) owns task transfer and task-scope completion.
- [Representation Dialect and Bridge](11-representation-dialect-and-bridge.md) owns cross-dialect storage and authority transfer.

## Reconciled specification

Rules below reconcile established syntax and semantics from current authoritative sources. Source anchors preserve traceability through the [source map](appendices/source-map.md). Unless labeled otherwise, rule statements are normative; examples are illustrative, and implementation freedom permits only behavior-preserving choices.

<a id="migrated-src-syn-ownership-001"></a>
### Ownership, access, and rebindability syntax

Ownership/access/rebindability keywords:

```text
shared: shared
mut: mut
non-rebindable: final
```

Ordinary local bindings default to unique ownership, const access, and rebindability, so those defaults need no keyword.

Callable parameters are different because an unqualified parameter means temporary access rather than transfer of ownership:

```text
MAPPING inspect(x: T)             -- temporary const access
WITHIN edit(mut x: T)             -- temporary mut access
WITHIN consume(unique x: T)       -- persistent unique ownership
WITHIN consumeMut(unique mut x: T) -- persistent unique ownership + mut access
WITHIN retain(shared x: T)        -- persistent shared ownership
```

`unique` is therefore meaningful in parameter contracts even though unique ownership is the default for ordinary local bindings. The caller establishes persistent ownership transfer explicitly with normal ownership actions.

Ownership-related actions:

```text
x: int = move y
x: int = copy y
x: int = share y
release x
```

`move` and `share` change ownership/lifetime relationships, not mutability.

<a id="migrated-src-syn-allocator-001"></a>
### Allocator-context syntax

Allocators are always explicit at the execution root. Nested code inherits the active allocator unless it establishes another allocator context. Allocator contexts/blocks use `@allocator`, and a single expression/result can select an allocator with the same syntax.

General:

```text
@allocator { ... }     -- allocator context for scope
expression @allocator  -- allocator context for one expression/result
```

Examples:

```text
@temporary {
    tree: Tree = parse(source)

    @persistent {
        result: Result = compile(tree)
    }
}

tree: Tree = parse(source) @persistent
node: Node = Node { value = value } @persistent
```

Allocators are implementations of a built-in `Allocator` interface. Creating the root allocator is a special bootstrap context: execution begins with no implicit allocator, and allocation before a root allocator has been established is a compile error.

An entrypoint may construct its root allocator or receive one from its entry environment. The constructor invocation below is schematic because allocator construction remains open:

```text
entry BEYOND main() @ArenaAllocator(...) {
    ...
}

entry<allocator: Allocator> BEYOND main() @allocator {
    ...
}
```

---

<a id="migrated-src-syn-initialization-001"></a>
### Initialization-refinement syntax

No specific keyword to declare an uninitialized state, but it can be checked in control flow:
```
value: T

...

if value is initialized {
    -- value: initialized T; usable here
}

if value is uninitialized {
    ...
}
```

Related open items: [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-initialization-001"></a>
### Initialization semantics

Initialization is a storage state, not a universal `null` value. `uninitialized` is not another possible value of ever `T`, instead, storage can exist without currently containing a live `T`. Conceptually:
```
storage for T
    ↓ initialize
live T
    ↓ move/destroy
storage for T
```

This unifies initialization and move semantics. Ordinary definite-initialization analysis can usually make this zero-cost:
```
x: int

if condition {
    x = 1
} else {
    x = 2
}

use(x)     -- valid
```
but:
```
x: int

if condition {
    x = 1
}

use(x)     -- compile error
```

Uninitialized is a distinct separate concept from `none`, which is a valid value signifying absence.

---

Related open items: [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-refinement-001"></a>
### State refinement

When control flow establishes a semantic fact about a value, the compiler uses a stronger version of that value's type within the region where the fact is known to hold. Types represent the strongest semantic facts currently established about a value; control flow may refine those facts, while mutation or escape may invalidate refinements that can no longer be guaranteed.

Related open items: [`OPEN-OWNERSHIP-003`](appendices/open-items.md#open-ownership-003--refinement-invalidation).

<a id="migrated-src-arch-sum-refinement-001"></a>
### Sum refinement

For a sum, explicit checks will narrow to the checked type.

```
shape: Circle | Rectangle | Triangle

if shape is Circle {
    -- shape: Circle
}
```

<a id="migrated-src-arch-domain-refinement-001"></a>
### Domain refinement

If an explicit check for a domain is made, the compiler will narrow the type within that context. If that explicit check can no longer be guaranteed, the type widens back to what was originally declared.

```
x: real

if x in d[0,1] {
    -- x: real d[0,1]

    x = unknownValue()

    -- x: real again
}
```

<a id="migrated-src-arch-initialization-refinement-001"></a>
### Initialization refinement

```
x: uninitialized T

x = value

-- x: initialized T
```

<a id="migrated-src-arch-ownership-refinement-001"></a>
### Ownership refinement

```
unique x: T

y = move x

-- unique y: T
-- x: uninitialized
```

Related open items: [`OPEN-OWNERSHIP-003`](appendices/open-items.md#open-ownership-003--refinement-invalidation).

<a id="migrated-src-arch-typestates-001"></a>
### Typestates

Typestates are struct-declared, compiler-tracked semantic states that describe guarantees which may change over the lifetime of a value.

A struct may declare one or more named state dimensions:

```text
struct File {
    states {
        lifecycle {
            default Closed
            Open
        }

        access {
            default Read
            Write
        }
    }
}
```

Each dimension may define a default state established by ordinary construction. Independent dimensions are expected to be orthogonal; where states strongly constrain one another, they should generally form a single state dimension instead.

Methods and other operations may require particular states and establish state transitions:

```text
struct File {
    BEYOND<filesystem> open(mut this: <lifecycle: Closed>)
        -> <lifecycle: Open>
}
```

Syntax v2 establishes `s<axis: State>` for general typestate qualification and contextual `<axis: State>` receiver requirements/results. Compiler checking must establish required pre-states and resulting post-states; broader transition behavior remains subject to refinement rules.

Typestate belongs to the semantic value rather than to an individual access path. Shared aliases therefore observe the same state transition:

```text
unique a: File s<lifecycle: Closed>
b = share a

a.open()

-- shared a: File s<lifecycle: Open>
-- shared b: File s<lifecycle: Open>
```

Uniqueness is required only when the operation itself requires unique ownership; typestate transitions do not inherently require it.

Typestate uses the ordinary refinement system. Control flow may narrow or widen known states, and any mutation, escape, or effect capable of invalidating an established state guarantee also invalidates or widens that typestate information.

Struct composition preserves typestates of composed values. Promotion affects name lookup only and does not merge state namespaces. Outer states that establish guarantees about field states or other field properties are unavailable pending [`OPEN-STATE-001`](appendices/open-items.md#open-state-001--aggregate-state-guarantees-over-fields).

Typestate representation is compiler-controlled. When the active state is statically known, it may require no runtime representation at all.

---

Related open items: [`OPEN-OWNERSHIP-003`](appendices/open-items.md#open-ownership-003--refinement-invalidation).

<a id="migrated-src-arch-ownership-001"></a>
### Ownership, Access, and Allocator Semantics

Memory and resource management are expressed through three related concepts:

1. **Lifetime** — how long the backing storage or resource may remain valid.
2. **Ownership** — how many persistent authorities exist over that value or resource.
3. **Access** — whether a particular authority may modify the semantic value.

These concepts are explicit semantic properties rather than pointer or reference representations. Physical pointers, addresses, reference-count fields, or other representation details are left to lowering where possible.

The language does not require a general source-level pointer/reference distinction such as `T`, `&T`, and `*T`. Ordinary use of a value provides temporary compiler-managed access, while persistent changes to ownership relationships are expressed explicitly.

The memory system can be understood through a small set of semantic concepts (elaborated below):

**Ownership state**

```text
unique      -- default
shared
```

**Access state**

```text
const access -- default
mut
```

**Explicit actions**

```text
move
copy
share
release
```

**Compiler-managed behavior**

```text
temporary access
implicit release at scope end
static refinement of shared -> unique where provable
definite initialization tracking
```

**Lifetime**

```text
temporary access
    <= ownership/binding
    <= allocator/storage
```

Allocators bound how long storage may exist; ownership determines which persistent authorities control that state within the bound; access determines what those authorities may do at a particular time.

The system deliberately expresses these semantic relationships directly while leaving pointers, references, relocation strategy, reference counting, physical addresses, and other representation choices to the compiler wherever possible.

Related open items: [`OPEN-OWNERSHIP-001`](appendices/open-items.md#open-ownership-001--ownership-escape-rules), [`OPEN-OWNERSHIP-002`](appendices/open-items.md#open-ownership-002--alias-behavior), [`OPEN-OWNERSHIP-003`](appendices/open-items.md#open-ownership-003--refinement-invalidation), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-ownership-state-001"></a>
### Ownership state

Persistent ownership has two primary states:

- **`unique`** — there is one persistent ownership authority for the semantic state.
- **`shared`** — multiple persistent ownership authorities may refer to the same semantic state.

`unique` is the default.

A unique value may still be temporarily accessed by called functions without becoming shared. Persistent sharing is introduced only through an explicit sharing operation.

For example, conceptually:

```text
unique a: T

inspect(a)     -- temporary access; a remains unique

b = share a

-- shared a: T
-- shared b: T
```

Uniqueness is a semantic guarantee rather than a statement that no machine pointer to the storage can temporarily exist. It means that no competing persistent ownership authority exists.

When all competing shares have been released, a remaining shared authority may be refined back to `unique` where the compiler can establish that it is once again the sole persistent authority.

<a id="migrated-src-arch-access-state-001"></a>
### Access state

Access has two primary states:

- **const access** — this access path may observe but not semantically modify the value.
- **`mut`** — this access path may modify the semantic value where otherwise permitted.

const access is the default.

Ownership and access are orthogonal, producing four conceptual combinations:

```text
unique T
unique mut T
shared T
shared mut T
```

These describe semantic permissions rather than physical representation.

For example, const access does not necessarily mean that no underlying bytes can ever be changed. Internal implementation changes that do not alter the observable semantic value may still be permitted by the callable and ownership rules.

Likewise, `shared mut` simply means that multiple persistent authorities refer to the same semantic state and this authority is allowed to modify it. Mutations through one authority are therefore observable through the others.

The compiler must not assume exclusive access to `shared mut` state.

<a id="migrated-src-arch-ownership-actions-001"></a>
### Ownership actions

Persistent ownership relationships are changed through a small number of explicit actions.

<a id="migrated-src-arch-move-001"></a>
### `move`

`move` transfers an existing value or ownership authority without duplicating the semantic value.

```text
b = move a
```

Conceptually:

```text
before:
    unique a: T

after:
    a: no live T
    unique b: T
```

The source binding returns to an uninitialized state after its live value has been moved.

Moving does not inherently require copying or relocating physical storage. The compiler may transfer ownership of the same backing representation where valid.

Related open items: [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-copy-001"></a>
### `copy`

`copy` creates a semantically independent value.

```text
b = copy a
```

Afterward, both values may be independently owned:

```text
unique a: T
unique b: T
```

Copying is distinct from sharing: `copy` creates another value, while `share` creates another authority over the same semantic state.

All fundamental semantic values are copyable by default. Aggregate values derive copyability recursively when all of their constituent values are copyable. A type for which semantic duplication is not valid may explicitly declare itself `uncopyable`, which also makes aggregates containing it uncopyable.

`copy` guarantees an independent, semantically equivalent value; it does not require a literal memory copy. The compiler may duplicate storage, use copy-on-write or another representation strategy, or lower trivial cases to a direct memory copy. Resource duplication that has distinct effects or failure semantics is an ordinary operation rather than semantic `copy`. Allocator fallibility rules apply when implementing a copy requires allocation.

Related open items: [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-share-001"></a>
### `share`

`share` creates another persistent ownership authority over the same semantic state.

```text
b = share a
```

Conceptually:

```text
before:
    unique a: T

after:
    shared a: T
    shared b: T
```

The semantic value itself is not duplicated.

Additional shares may be created from already shared state where permitted.

Related open items: [`OPEN-OWNERSHIP-002`](appendices/open-items.md#open-ownership-002--alias-behavior), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-release-001"></a>
### `release`

`release` ends the current binding's ownership or access relationship before its natural lifetime would otherwise end.

```text
release x
```

After release, that binding no longer contains a live relationship to the value or resource and cannot be used as though it still did.

For a uniquely owned resource, release may immediately cause deterministic cleanup.

For a shared resource, release ends one share. If no other shares remain, the final release performs the appropriate cleanup. If exactly one authority remains, that authority may be refined back to `unique` where this can be established.

`release` is not limited to ordinary values. The same semantic operation may apply to other owned resources where the concept of explicitly relinquishing ownership is meaningful.

Related open items: [`OPEN-EXEC-003`](appendices/open-items.md#open-exec-003--cleanup-on-exit-paths), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-temporary-access-001"></a>
### Temporary access

Ordinary use does not implicitly copy, move, or share a value.

For example:

```text
f(x)
```

provides temporary access to `x` according to the callable's parameter contract.

A parameter requiring const access may temporarily observe the value:

```text
MAPPING length(data: Buffer) -> int
```

A parameter requiring mutable access may temporarily modify caller-visible state where the callable kind permits it:

```text
WITHIN normalize(mut data: Buffer)
```

These temporary accesses:

- do not create persistent ownership;
- do not permanently change `unique` into `shared`;
- are bounded by compiler-managed lifetime analysis;
- end once they are no longer needed.

This temporary-access model provides the semantic role commonly handled by explicit reference or borrow types without requiring a separate source-level pointer/reference vocabulary.

A parameter without an ownership qualifier receives temporary access. `T` therefore means temporary const access by default, while `mut T` means temporary mutable access. A parameter declared `unique T` or `shared T` instead receives persistent ownership authority of that kind. The caller must explicitly establish that relationship, for example with `move` or `copy` for a unique parameter and `share` for a shared parameter. Ownership and access remain orthogonal, so a callable may for example take `unique T` ownership without receiving semantic mutation permission.

Related open items: [`OPEN-EXEC-002`](appendices/open-items.md#open-exec-002--temporary-lifetime), [`OPEN-OWNERSHIP-002`](appendices/open-items.md#open-ownership-002--alias-behavior).

<a id="migrated-src-arch-lifetime-001"></a>
### Lifetime hierarchy

Three related lifetime scales are distinguished:

```text
temporary access lifetime
        <=
binding / ownership lifetime
        <=
allocator / storage lifetime
```

A temporary access cannot remain valid beyond the ownership authority from which it was derived.

A value or ownership authority cannot remain live beyond the allocator or storage region backing it.

These relationships are compile-time constraints wherever they can be established statically.

---

Related open items: [`OPEN-OWNERSHIP-001`](appendices/open-items.md#open-ownership-001--ownership-escape-rules), [`OPEN-EXEC-003`](appendices/open-items.md#open-exec-003--cleanup-on-exit-paths).

<a id="migrated-src-arch-allocator-001"></a>
### Allocator Contexts

Allocators define the outer lifetime and placement context for owning storage.

Every scope has a current allocator. The program establishes an initial allocator explicitly at its root; no allocator is assumed implicitly at the top level. Nested scopes and called functions inherit the active allocator unless another allocator context is explicitly selected.

An allocator context is introduced conceptually using `@name`:

```text
@temporary {
    tree = parse(source)
    analyze(tree)
}
```

Nested scopes inherit the allocator automatically:

```text
@temporary {
    tree = parse(source)

    {
        result = analyze(tree)
    }
}
```

A nested scope may override it:

```text
@temporary {
    tree = parse(source)

    @persistent {
        result = compile(tree)
    }
}
```

A single allocation or expression may also explicitly select an allocator:

```text
tree = parse(source) @persistent
node = Node { ... } @persistent
```

Syntax v2 establishes prefix `@allocator { ... }` for a scoped allocator context and postfix `expression @allocator` for one expression or result. Full precedence integration remains part of the concrete-grammar blocker.

Related open items: [`OPEN-OWNERSHIP-001`](appendices/open-items.md#open-ownership-001--ownership-escape-rules), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-default-allocator-001"></a>
### Default allocator behavior

Ordinary functions require no allocator annotation.

They inherit the caller's current allocator, including its fallibility contract, for internal owning allocations and returned owning values unless they explicitly introduce another allocator context.

For example:

```text
MAPPING parse(source: str) -> Tree {
    ...
}
```

may construct its returned `Tree` using storage appropriate to the caller's active allocator.

A callable needing temporary storage may introduce an internal allocator. The `Arena(...)` construction below is schematic pending the allocator-construction contract:

```text
MAPPING parse(source: str) -> Tree {
    scratch = Arena(infallible)

    @scratch {
        -- temporary internal work
    }

    return buildTree()
}
```

The temporary allocator is internal implementation state and does not become semantically observable merely because it exists.

<a id="migrated-src-arch-allocator-fallibility-001"></a>
### Allocator fallibility

Fallibility is part of an allocator's explicit semantic contract and is chosen when the allocator is created. Exact construction syntax and required constructor contracts remain open under [`OPEN-ALLOCATOR-001`](appendices/open-items.md#open-allocator-001--allocator-construction-contract).

An **infallible allocator** promises successful allocation within its semantic contract. Failure of the execution environment to honor that contract is outside normal recoverable program semantics rather than an `AllocationError` silently introduced into every allocating expression.

A **fallible allocator** makes allocation failure program-visible. Allocation may then produce an ordinary `error<Allocation>`, which is handled and propagated using the normal error system.

Required standard allocator strategies and which support fallible or infallible construction remain open under [`OPEN-ALLOCATOR-002`](appendices/open-items.md#open-allocator-002--standard-allocator-inventory). Any established fallibility choice is inherited with that allocator context.

A callable may use a fallible allocator without exposing its failure when it can prove the required allocation succeeds or recover internally while preserving the same declared semantic result. If observable success or failure depends on mutable allocator availability, that dependency must be reflected in the callable's semantic boundary and cannot remain a `MAPPING` implementation detail.

Related open items: [`OPEN-EXEC-004`](appendices/open-items.md#open-exec-004--failure-and-return-completion-behavior).

<a id="migrated-src-arch-allocator-region-001"></a>
### Allocators as lifetime regions

An allocator places a hard upper bound on the lifetime of values whose storage depends upon it.

A value may not remain live beyond the lifetime of its backing allocator.

However, the **binding** holding that value may remain in scope.

For example:

```text
x: T               -- uninitialized

@temporary {
    x = makeT()
    -- x: live T @temporary
}

-- @temporary ends
-- x: uninitialized again
```

The value is destroyed when `@temporary` ends because its storage cannot survive that allocator. The binding `x` itself remains valid storage capable of holding another future `T`.

Attempting to use `x` as a live value afterward is a compile error:

```text
x: T

@temporary {
    x = makeT()
}

use(x)      -- error: x is uninitialized
```

This follows the general initialization model:

```text
uninitialized
    ↓ initialize
live T @allocator
    ↓ release / destruction / allocator end
uninitialized
```

Allocator lifetime therefore constrains the value, not necessarily the lexical lifetime of the binding that once contained it.

Related open items: [`OPEN-OWNERSHIP-001`](appendices/open-items.md#open-ownership-001--ownership-escape-rules), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

<a id="migrated-src-arch-allocator-cleanup-001"></a>
### Deterministic allocator cleanup

Allocators are themselves owned resources and are cleaned up deterministically when their lifetime ends. Values may not outlive the allocator backing their storage.

Ending an allocator context is stronger than releasing an individual value.

Conceptually:

```text
@temporary {
    a = ...
    b = ...
    c = ...
}
```

ends the lifetime of all storage dependent upon `@temporary`.

This gives the compiler freedom to implement allocator regions efficiently, including:

- bulk cleanup;
- arena or bump allocation;
- elimination of individual frees;
- allocation coalescing;
- reuse of temporary storage;
- removal of allocator metadata when allocator identity is statically known.

The existing allocator model explicitly permits the compiler to eliminate allocator metadata and perform arena-like optimization where safe.

Related open items: [`OPEN-EXEC-003`](appendices/open-items.md#open-exec-003--cleanup-on-exit-paths).

<a id="migrated-src-arch-allocator-move-001"></a>
### Moving between allocators

`move` may also be used to establish a value under a different allocator lifetime. Moving between allocator contexts requires `unique` ownership, because relocation may change the value's backing storage. Shared values must first return to a provably unique ownership state before they can be moved between allocators.

Conceptually:

```text
@temporary {
    x = makeT()

    x = move x @persistent
}
```

This preserves the semantic value while establishing storage whose lifetime is compatible with `@persistent`.

An ownership-only move:

```text
y = move x
```

may simply transfer authority over existing storage.

A move targeting another allocator may require physical relocation, reconstruction of backing allocations, or no physical movement at all if the compiler can prove that the existing representation already satisfies the target lifetime.

The programmer specifies the semantic transition; physical relocation is a lowering concern.

This follows the broader rule that semantic identity is independent of storage identity unless representation itself is part of the contract.

---

Related open items: [`OPEN-OWNERSHIP-001`](appendices/open-items.md#open-ownership-001--ownership-escape-rules), [`OPEN-OWNERSHIP-004`](appendices/open-items.md#open-ownership-004--binding-value-authority-and-storage-relationship).

## Migration state

All authoritative source-map rows owned by this chapter are reconciled. Chapter remains **Draft** until later implementation blockers close.
