# Bound temporary access and transfer owned results

[Subsections](README.md) · [OPEN-BRIDGE-002](../../../../specification/appendices/open-items.md#open-bridge-002--cross-bridge-lifetime-cleanup-failure-and-resource-transfer)

Trace a semantic operation that uses mapped storage internally and returns an independent result. Then trace an owned `File` handoff. Identify which authority keeps storage valid, when temporary downward access ends, and who owns final cleanup.

## Check on paper

Reject a result that escapes with an owner-dependent view. For retained outbound storage, follow unique backing or an owned copy into its handle. The foreign-adoption subsection covers conversion of that handle to a region.

[SPEC-11 · ownership across the bridge](../../../../specification/11-representation-dialect-and-bridge.md#ownership-across-the-bridge) · [SPEC-11 · temporary downward access](../../../../specification/11-representation-dialect-and-bridge.md#temporary-downward-access) · [Semantic operations and owned handoffs](../../../../design/decisions/semantic-operations-and-owned-handoffs.md) · [Bind region construction to the adopting provider](../representation-002/adoption.md)
