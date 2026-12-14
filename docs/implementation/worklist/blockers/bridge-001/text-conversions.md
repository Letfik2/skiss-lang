# Check registered text conversion coverage

[Subsections](README.md) · [OPEN-BRIDGE-001](../../../../specification/appendices/open-items.md#open-bridge-001--bridge-value-mapping-and-guarantee-establishment)

Index the existing encode and decode cases for ASCII, UTF-8, UTF-16LE/BE, and UTF-32LE/BE. Use the encoded type to select one accessible live `TextEncoding<E, S, D>` registration. Keep byte order and any framing explicit.

## Check on paper

Trace malformed input, unrepresentable text, and missing or ambiguous registration using the SPEC-11 cases. Preserve the checked `BadConversion` result, separate allocation failure, private per-conversion state, fixed `WITHIN` hooks, and cleanup of partial results.

[SPEC-11 · semantic values in the representation dialect](../../../../specification/11-representation-dialect-and-bridge.md#semantic-values-in-the-representation-dialect) · [SPEC-11 · TextEncoding protocol signatures and execution](../../../../specification/11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution) · [Registered text conversions](../../../../design/decisions/registered-text-encoding-conversions.md)
