# Work through operations on foreign-owned storage

[Subsections](README.md) · [OPEN-REPRESENTATION-002](../../../../specification/appendices/open-items.md#open-representation-002--raw-pointers-and-addresses)

Use the existing Vulkan paper example to check create-info and `pNext` preparation, count/output enumeration, mapped upload through `memcpy`, and teardown. At each step identify the C-local carrier, the explicit conversion, or the compatible header function that performs the operation.

## Check on paper

Check fixed projections and bounds, mapped-storage ownership, and the use of a helper where an offset needs one. Direct pointer indexing is invalid. Preserve the same-call callback limit when assessing a retained debug messenger. The deliverable is a worked specification example.

[SPEC-11 · operations on foreign owned storage](../../../../specification/11-representation-dialect-and-bridge.md#operations-on-foreign-owned-storage) · [Vulkan interoperability audit · representative paths](../../../vulkan-interop-audit.md#representative-paths) · [Vulkan interoperability audit · specification review criterion](../../../vulkan-interop-audit.md#specification-review-criterion)
