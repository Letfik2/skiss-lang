# Assemble task and synchronization forms

[Subsections](README.md) · [OPEN-PARSER-001](../../../../specification/appendices/open-items.md#open-parser-001--complete-concrete-grammar)

Write the productions for `concurrent`, direct task invocation, task result binding, task domains and domain-indexed results, and `lock`. Use the existing allocator-source form where allowed on a task.

## Check on paper

Parse a single task and a domain-indexed task from SPEC-10. Check that `try` cannot wrap the direct invocation at the task-declaration boundary and that synchronization regions use the existing block grammar.

[SPEC-03 · concurrency forms](../../../../specification/03-syntactic-grammar.md#concurrency-forms) · [SPEC-10 · concurrency syntax](../../../../specification/10-concurrency.md#concurrency-syntax)
