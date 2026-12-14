# Vulkan interoperability feasibility

Date: 2026-11-14. Documentation-based assessment, not a compiled Skiss binding or rendering test. The helper-based approach was accepted after this assessment; no callback or pointer-access expansion is selected.

## Conclusion

Requiring foreign-memory modification to occur through C calls does not inherently require handwritten C. Existing Vulkan and C-library functions are usable helpers. A basic Vulkan binding/upload path appears compatible with the accepted design once its ordinary conversion and carrier-storage rules are fully integrated. This is an architectural inference, not a claim that every Vulkan feature is expressible in the current incomplete specification.

The user's preference is to use C helpers for modification of memory not owned as a Skiss value, avoiding new modification syntax or half-owned values. They ask whether that choice forces additional C source for framework integration. The user subsequently confirmed the helper-based preference under P5-FOREIGN-AUDIT-03, explicitly requiring specification-only review rather than buildable verification.

## Representative paths

| Vulkan pattern | Assessment against Skiss |
| --- | --- |
| Instance/device creation, destruction, commands | Header-backed C calls, sealed handles, explicit scalar conversions, and existing cleanup are the intended route |
| Create-info structs and pNext chains | C-local carrier member assignments and pointer conversions are intended to express them; nested pointer construction and full initialization need concrete binding examples before claiming complete coverage |
| Enumerate devices or properties | Two-call count/output-array pattern fits C output storage; runtime-sized carrier arrays need grammar/type-checking validation, not an assumed public C array type |
| Upload ordinary Skiss-owned bytes into mapped Vulkan memory | vkMapMemory yields a sealed void pointer; call existing memcpy with it and an explicit source-pointer conversion; synchronize/flush as Vulkan requires; no handwritten helper is inherently necessary |
| Small inline buffer update | vkCmdUpdateBuffer copies supplied data during the call and is bounded to 65536 bytes with alignment restrictions; it is not a general replacement for mapped/staging uploads |
| Direct Skiss loop writing mapped memory | Not supplied by ordinary owned-array conversion or current region adoption; C call route avoids that requirement |
| Arbitrary offset into a persistently mapped allocation | Existing Skiss foreign surface disallows pointer arithmetic; memcpy itself takes pointers, not a destination offset. A supplied helper, suitable map-range strategy, or additional supported mechanism may be needed. Do not claim every offset operation is free of extra C or performance tradeoffs |
| Vulkan debug messenger implemented in Skiss | Messenger stores a callback for later Vulkan operations; current same-call-only callback conversion cannot supply it. Skip this optional facility or use an existing/native bridge that handles the callback without retaining a Skiss callback; otherwise extend callback support separately |

The mapped pointer is not automatically an independently owned MemoryRegion. Vulkan retains mapping/allocation and synchronization responsibilities. The accepted nominal-resource contract can own the Vulkan handles and issue unmap/free calls; adoption must not be used to bypass its stronger exclusive-storage conditions.

## Existing helper example

An adapter can conceptually perform these operations entirely from Skiss source:

1. Obtain a mapped pointer through vkMapMemory into C-local output storage.
2. Explicitly convert initialized Skiss-owned upload storage to a compatible C source pointer.
3. Call header-declared memcpy with the mapped destination, source, and converted count.
4. Issue required noncoherent flush/synchronization and unmap at the appropriate time.

The foreign pointer stays sealed and only enters compatible C calls. This follows the accepted distinction between passing C carriers to C functions and passing converted Skiss values to ordinary Skiss functions. It does not invent raw pointer dereference in Skiss. Copying through memcpy can entail additional memory traffic relative to generating data directly in mapped storage; it is not promised to be cost-free.

## Sources

- [vkMapMemory](https://docs.vulkan.org/refpages/latest/refpages/source/vkMapMemory.html): void-pointer output and application synchronization responsibilities.
- [Khronos vertex-buffer tutorial](https://docs.vulkan.org/tutorial/latest/04_Vertex_buffers/01_Vertex_buffer_creation.html): map, memcpy, and unmap upload pattern.
- [vkCmdUpdateBuffer](https://docs.vulkan.org/refpages/latest/refpages/source/vkCmdUpdateBuffer.html): call-time source copy, 65536-byte limit, and alignment requirements.
- [VkInstanceCreateInfo](https://docs.vulkan.org/refpages/latest/refpages/source/VkInstanceCreateInfo.html): input pointer/array structure.
- [vkEnumeratePhysicalDevices](https://docs.vulkan.org/refpages/latest/refpages/source/vkEnumeratePhysicalDevices.html): count plus output array.
- [vkCreateDebugUtilsMessengerEXT](https://docs.vulkan.org/refpages/latest/refpages/source/vkCreateDebugUtilsMessengerEXT.html): stored callback used for events over messenger lifetime.
- [SPEC-11](../specification/11-representation-dialect-and-bridge.md): accepted local C carrier operations, explicit conversions, no pointer arithmetic, and call-bounded callbacks.

## Specification review criterion

Use create-info/pNext construction, enumeration, mapped upload through existing memcpy, and teardown as worked specification examples. Review them on paper for consistency with the defined rules, explicitly excluding unsupported retained debug callbacks. There is no buildable Skiss compiler, and compiling or running Vulkan is not a prerequisite for specification closure. Examples may identify concrete missing conversion or carrier rules; they do not prove executable or complete framework/extension coverage.
