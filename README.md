# skiss-lang

`skiss` is a programming language pet-project. "Skiss" is the Swedish for "sketch", named with the hope that the language will be effortless to use.

## Language description and philosophy

The language consists of two different dialects.
1. A semantic dialect meant for higher level programming, where semantics takes the forefront over physical representation and low-level details.
2. A representation dialect where low-level representation and interactions are .

The north stars of the project are:
- **Help the compiler help you:** `skiss` should encourage programmers to express useful semantic information explicitly so the compiler can improve correctness, testing, optimization, and understanding.
- **Concepts should be simple, powerful, and reusable:** `skiss` prefers a small number of orthogonal semantic mechanisms that combine broadly, over many specialized constructs solving variations of the same problem.
- **Express meaning; lower representation:** Semantic source code should primarily specify semantic requirements and guarantees, while physical representation and implementation are left to lowering. When physical representation is itself part of the required contract, that work belongs explicitly in the representation dialect rather than being mixed into ordinary semantic source.

