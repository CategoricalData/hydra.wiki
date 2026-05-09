# Code organization

This page describes Hydra's code organization pattern used across multiple language implementations.

## The packages/heads/dist pattern

Hydra uses a consistent **separation between hand-written and generated code**
organized into three top-level directories.

### Principle

- **`packages/`** holds a package's DSL-based module definitions, plus source-language helpers used to write them.
- **`heads/`** holds per-host runtimes that run those modules after they have been translated to a target language.
- **`dist/`** holds generated and copied artifacts, never edited by hand.

The test for whether a file belongs in `packages/` or `heads/`: does it describe (or help describe) Hydra modules,
or does it run them after translation?
Description goes in `packages/`; running goes in `heads/`.

A package's source-language helpers (such as extra DSLs convenient for specifying that package's module definitions)
live alongside the package's DSL sources in `packages/`, written in the same language as the sources.
In some cases these helpers can be exported and reused by other packages written in the same source language.

The Hydra repository is not a place for general-purpose utilities written in a specific host language.
Host-specific code that is not part of writing or running Hydra modules belongs elsewhere.
The one deliberate exception is **`bindings/`**, which holds host-specific third-party integrations —
adapters and utilities that connect Hydra to external systems in a particular host language.
Code in `bindings/` is not for runtime or bootstrapping and is not subject to the `packages/` vs `heads/` rule.

### Directory structure

- **`packages/`** - DSL source packages (Haskell-based)
  - `packages/hydra-kernel/` - Kernel type and term modules (the heart of Hydra,
    written in the Hydra DSL)
  - `packages/hydra-haskell/` - Haskell coder DSL sources
  - `packages/hydra-java/`, `packages/hydra-python/`, `packages/hydra-scala/`,
    `packages/hydra-lisp/` - Per-target coder DSL sources
  - `packages/hydra-pg/` - Property graph models and coders (Pg, Cypher, Tinkerpop, Graphviz)
  - `packages/hydra-rdf/` - RDF, SHACL, OWL, ShEx, and XML schema models
  - `packages/hydra-ext/` - Long-tail extension coders
    (Avro, Protobuf, GraphQL, Cpp, Csharp, Go, Rust, TypeScript, Yaml, ...)
  - `packages/hydra-coq/`, `packages/hydra-javascript/`, `packages/hydra-wasm/` - Additional targets

- **`heads/`** - Hand-written runtime code per language
  - `heads/haskell/` - Haskell primitives, DSL helpers, code generation utilities, tests
  - `heads/java/` - Java primitives, utilities, framework classes, tests
  - `heads/python/` - Python primitives, DSL utilities, tests
  - `heads/scala/` - Scala primitives, tests

- **`dist/`** - Generated code per language
  - `dist/haskell/hydra-kernel/` - Generated Haskell kernel
  - `dist/java/hydra-kernel/` - Generated Java kernel
  - `dist/python/hydra-kernel/` - Generated Python kernel
  - `dist/scala/hydra-kernel/` - Generated Scala kernel
  - (and similar for Lisp dialects and JSON)

### Benefits

This separation serves several purposes:

1. **Clear distinction** - Easy to identify what is hand-written vs. generated
2. **Multi-language parity** - Same DSL sources generate Haskell, Java, Python, Scala, and Lisp implementations
3. **Reproducibility** - Generated code can be recreated from sources at any time
4. **Version control** - Both source and generated code are checked in, enabling:
   - Tracking changes and reviewing diffs
   - Understanding the impact of DSL changes
   - Bisecting regressions across generations
5. **Separation of concerns** - Language-specific runtime code stays in `heads/`, while the kernel remains pure in `dist/`

### Generated code markers

All generated files include a header comment indicating they should not be manually edited. For example in Java:

```java
// Note: this is an automatically generated file. Do not edit.
```

Or in Haskell:

```haskell
-- Note: this is an automatically generated file. Do not edit.
```

### Regenerating code

Generated code should be regenerated whenever DSL sources change. See the specific README files for each package:

- [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-haskell/README.md#code-generation) -
  Haskell code generation
- [Hydra-PG README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/README.md) -
  Property graph coders and models
- [Hydra-Java README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-java/README.md) - Building Java artifacts

### Test code

Generated tests follow the same pattern as generated main code:

- **`dist/<lang>/hydra-kernel/src/test/`** - Generated test code
  - Common test suite ensuring parity across implementations
  - Generated from the same test specifications
  - Validates that all language implementations behave identically

## Implementation-specific details

Each Hydra package adapts this pattern to its language and purpose:

### Hydra-Haskell

The Haskell implementation serves as the **bootstrapping implementation** for the entire Hydra project.
Hand-written sources are split between `packages/hydra-kernel/` (kernel type and term specifications),
`packages/hydra-haskell/` (Haskell coder DSL sources), and `heads/haskell/` (runtime: primitives,
DSL helpers, code generation drivers, tests). Generated code lives under `dist/haskell/`.

- **`packages/hydra-kernel/src/main/haskell/`** contains:
  - Kernel type and term DSL specifications (`Hydra/Sources/Kernel/Types/`, `Hydra/Sources/Kernel/Terms/`)
  - Primitive function registration (`Hydra/Sources/Libraries.hs`)
- **`packages/hydra-haskell/src/main/haskell/`** contains:
  - Haskell coder DSL sources (`Hydra/Sources/Haskell/`)

- **`heads/haskell/src/main/haskell/`** contains:
  - DSL helpers and wrappers (`Hydra/Dsl/Meta/`)
  - Native primitive implementations (`Hydra/Lib/`)
  - Code generation utilities (`Hydra/Generation.hs`)

- **`dist/haskell/hydra-kernel/src/main/haskell/`** contains:
  - Complete generated kernel implementation
  - Generated DSL modules (`Hydra/Dsl/`) with constructors, accessors, and updaters for all Hydra types
  - Generated from DSL sources via `writeHaskell` and `writeDslHaskell`

See [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-haskell/README.md) for details.

### Hydra-Java

The Java implementation provides a Java API for Hydra with the same kernel semantics.
Hand-written sources live under `heads/java/` and generated code under `dist/java/hydra-kernel/`.

- **`heads/java/src/main/java/`** contains:
  - Hand-written primitive function implementations (`hydra/lib/`)
  - Core utilities (`hydra/util/`)
  - Framework classes (`hydra/tools/`)
  - Core algorithms (`Rewriting.java`, `Reduction.java`)
  - Language-specific parsers

- **`dist/java/hydra-kernel/src/main/java/`** contains:
  - Generated Java code from Hydra DSL sources
  - Core types (`hydra/core/`)
  - Graph and module structures
  - Type adapters and computational abstractions
  - Generated via `writeJava` in heads/haskell

Uses the [visitor pattern](https://garciat.com/posts/java-adt) for representing algebraic data types in Java.

See [Hydra-Java README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-java/README.md) for details.

### Domain packages (hydra-pg, hydra-rdf, hydra-ext)

Extension modules are organized into three domain-specific packages:

- **`packages/hydra-pg/`** - Property graph models, coders, and related tools.
  See the [Hydra-PG README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/README.md).
  - PG data model (`Hydra/Sources/Pg/`)
  - GraphSON, GQL, Cypher, TinkerPop syntax models
  - Graphviz support

- **`packages/hydra-rdf/`** - RDF, SHACL, OWL, ShEx, and XML schema models.
  See the [Hydra-RDF README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-rdf/README.md).
  - RDF syntax model (`Hydra/Sources/Rdf/`)
  - SHACL model and coder (`Hydra/Sources/Shacl/`)
  - OWL 2 syntax model (`Hydra/Sources/Owl/`)

- **`packages/hydra-ext/`** - Long-tail extension coders
  - Avro, Protobuf, GraphQL, Pegasus
  - Cpp, Csharp, Go, Rust, TypeScript syntax models
  - Kusto, Delta, Datalog, JSON Schema, YAML, and other miscellaneous models

Generated code for these packages lives in `dist/*/hydra-pg/`, `dist/*/hydra-rdf/`, and `dist/*/hydra-ext/`.
Demos are in `demos/` at the repository root.

### Hydra-Python

The Python implementation uses the same pattern as other implementations.
Hand-written sources live under `heads/python/` and generated code under `dist/python/hydra-kernel/`.

- **`heads/python/src/main/python/`** contains:
  - Hand-written primitive implementations (`hydra/lib/`)
  - DSL utilities (`hydra/dsl/`)
  - Language-specific parsers and extensions

- **`dist/python/hydra-kernel/src/main/python/`** contains:
  - Generated Python code from Hydra DSL sources
  - Core types (`hydra/core.py`)
  - Graph and module structures (`hydra/graph.py`, `hydra/module.py`)
  - Type inference and checking (`hydra/inference.py`, `hydra/checking.py`)
  - Term transformations (`hydra/reduction.py`, `hydra/rewriting.py`, `hydra/hoisting.py`)
  - Generated via `writePython` in heads/haskell

- **`dist/python/hydra-kernel/src/test/python/`** contains:
  - Generated test suite ensuring parity with Haskell, Java, Python, Scala, and Lisp
  - Generation tests (terms generated to Python and executed)

See [Hydra-Python README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-python/README.md) for details.

## Related topics

- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md) -
  Detailed implementation guide including the bootstrap process
- [Testing](Testing) - Common test suite and language-specific testing
- [Concepts](Concepts) - Core concepts and design principles
