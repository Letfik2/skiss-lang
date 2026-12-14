# Semantic Reconciliation Decisions

These accepted records document semantic supersessions and Phase 5 blocker-resolution decisions. Editorial normalization follows established authority directly and does not receive a separate record.

| ID | Decision | Status |
|---|---|---|
| `DEC-SCOPE-001` | [Full documented first-compiler baseline](first-compiler-scope.md) | Accepted |
| `DEC-CALLABLE-001` | [Distinct method and function call forms](method-and-function-call-forms.md) | Accepted |
| `DEC-SUM-001` | [Repeated sum alternatives](repeated-sum-alternatives.md) | Accepted |
| `DEC-NUMERIC-001` | [Bounds-only infinity](bounds-only-infinity.md) | Accepted |
| `DEC-GUARANTEE-001` | [Trusted axioms](trusted-axioms.md) | Accepted |
| `DEC-PROTOCOL-001` | [Compiler-owned protocols and registration](protocol-registration.md) | Accepted |
| `DEC-PROTOCOL-002` | [Foreign memory adoption protocol](foreign-memory-provider.md) | Accepted |
| `DEC-PROTOCOL-003` | [Registered text-encoding conversions](registered-text-encoding-conversions.md) | Accepted TextEncoding API and conversion policy; grammar integration and broader boundary validation remain |
| `DEC-ABI-001` | [C ABI foreign-binding and sealed-carrier model](c-abi-foreign-bindings.md) | Accepted |
| `DEC-LAYOUT-001` | [Shared power-of-two alignment domain](power-of-two-alignment.md) | Accepted starting baseline; remaining layout contracts open |
| `DEC-LAYOUT-002` | [Checked memory requests, positive extents, and layout inspection](checked-memory-requests-and-layout-inspection.md) | Accepted behavior; API spelling and integration open |
| `DEC-COMPILER-001` | [Explicit compiler-owned bodyless declarations](compiler-owned-bodyless-callables.md) | Accepted; plain protocol retained |
| `DEC-BRIDGE-001` | [Paired bridge declarations](bridge-declaration-pairing.md) | Accepted |
| `DEC-BRIDGE-002` | [Whole-boundary bridge mapping](whole-boundary-bridge-mapping.md) | Accepted provisional baseline |
| `DEC-BRIDGE-003` | [Historical declarative bridge model](declarative-bridge-mapping.md) | Body model superseded by DEC-BRIDGE-011; vocabulary/correspondence retained |
| `DEC-BRIDGE-004` | [Proof-only logical bridge mapping](proof-only-bridge-mapping.md) | Accepted; explicitly checked text conversion extended by DEC-PROTOCOL-003 |
| `DEC-BRIDGE-005` | [Specific semantic operations and owned handoffs](semantic-operations-and-owned-handoffs.md) | Accepted |
| `DEC-BRIDGE-006` | [Opaque bridged types and representation cleanup](opaque-bridged-types-and-cleanup.md) | Accepted direction; details open |
| `DEC-BRIDGE-007` | [Compiler-owned bridge lifecycle interfaces](bridge-lifecycle-interfaces.md) | Accepted lifecycle policy and hook signatures; grammar integration remains open |
| `DEC-BRIDGE-008` | [Nested bridge methods and contextual pairing](nested-bridge-callable-declarations.md) | Accepted layout; signatures and full grammar open |
| `DEC-BRIDGE-009` | [Explicit semantic signatures, component bindings, and bridge-local results](bridge-local-semantic-parameters.md) | Accepted direction; name lookup, conversions, and grammar open |
| `DEC-BRIDGE-010` | [One bridged type/function identity and ordinary receiver access](bridged-object-identity-and-receivers.md) | Accepted clarification |
| `DEC-BRIDGE-011` | [Ordinary bridge function implementations](ordinary-bridge-function-bodies.md) | Accepted clarification; restricted declarative body model superseded |
| `DEC-BRIDGE-012` | [Dialect-difference conversions and ordinary shared types](dialect-difference-conversion-coverage.md) | Accepted full coverage, shared-type pass-through, ordinary aggregates, and crossing-only specialization |
