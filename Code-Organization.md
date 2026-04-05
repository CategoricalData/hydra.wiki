# Code organization

This page describes Hydra's code organization pattern used across multiple language implementations.

## The src/main vs src/gen-main pattern

Hydra uses a consistent **separation between hand-written and generated code** across its Haskell,
Java, and extension packages.
This architectural pattern provides clear boundaries
between source specifications and generated implementations.

### Directory structure

All Hydra packages using this pattern have two primary source directories:

- **`src/main/`** - Hand-written source code
  - Language-specific implementations
  - Primitive function implementations
  - Core utilities and algorithms
  - DSL syntax definitions
  - Domain models and specifications

- **`src/gen-main/`** - Generated code
  - Automatically created from Hydra DSL sources
  - Core types and kernel implementation
  - Language bindings and coders
  - Generated from the same DSL sources for multi-language parity

### Benefits

This separation serves several purposes:

1. **Clear distinction** - Easy to identify what is hand-written vs. generated
2. **Multi-language parity** - Same DSL sources generate Haskell, Java, Python implementations
3. **Reproducibility** - Generated code can be recreated from sources at any time
4. **Version control** - Both source and generated code are checked in, enabling:
   - Tracking changes and reviewing diffs
   - Understanding the impact of DSL changes
   - Bisecting regressions across generations
5. **Separation of concerns** - Language-specific optimizations stay in src/main, while the kernel remains pure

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

- [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/README.md#code-generation) -
  Haskell code generation
- [Hydra-Ext README](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/README.md#code-generation) -
  Java, Python, Scala, and Lisp code generation
- [Hydra-Java README](https://github.com/CategoricalData/hydra/blob/main/hydra-java/README.md) - Building Java artifacts

### Test code

Some packages also use a similar pattern for tests:

- **`src/gen-test/`** - Generated test code
  - Common test suite ensuring parity across implementations
  - Generated from the same test specifications
  - Validates that all language implementations behave identically

## Implementation-specific details

Each Hydra package adapts this pattern to its language and purpose:

### Hydra-Haskell

The Haskell implementation serves as the **bootstrapping implementation** for the entire Hydra project.

- **src/main/haskell/** contains:
  - DSL helpers and wrappers (`Hydra/Dsl/Meta/`)
  - Kernel specifications written in DSL (`Hydra/Sources/`)
  - Native primitive implementations (`Hydra/Lib/`)
  - Code generation utilities (`Hydra/Generation.hs`)

- **src/gen-main/haskell/** contains:
  - Complete generated kernel implementation
  - Generated DSL modules (`Hydra/Dsl/`) with constructors, accessors, and updaters for all Hydra types
  - Generated from DSL sources via `writeHaskell` and `writeDslHaskell`

See [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/README.md) for details.

### Hydra-Java

The Java implementation provides a Java API for Hydra with the same kernel semantics.

- **src/main/java/** contains:
  - Hand-written primitive function implementations (`hydra/lib/`)
  - Core utilities (`hydra/util/`)
  - Framework classes (`hydra/tools/`)
  - Core algorithms (`Rewriting.java`, `Reduction.java`)
  - Language-specific parsers

- **src/gen-main/java/** contains:
  - Generated Java code from Hydra DSL sources
  - Core types (`hydra/core/`)
  - Graph and module structures
  - Type adapters and computational abstractions
  - Generated via `writeJava` in hydra-ext

Uses the [visitor pattern](https://garciat.com/posts/java-adt) for representing algebraic data types in Java.

See [Hydra-Java README](https://github.com/CategoricalData/hydra/blob/main/hydra-java/README.md) for details.

### Hydra-Ext

The extensions package contains domain-specific coders, models, and tools.

- **src/main/haskell/** contains:
  - Language coders (`Hydra/Ext/Staging/`)
  - Domain models and syntax definitions (`Hydra/Ext/Sources/`)
  - Demonstration applications (`Hydra/Ext/Demos/`)
  - Analysis utilities (`Hydra/Ext/Tools/`)

- **src/gen-main/haskell/** contains:
  - Generated Haskell APIs from domain models
  - Typed interfaces to external formats

- **src/gen-main/java/** (not checked in) can be generated on demand

See [Hydra-Ext README](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/README.md) for details.

### Hydra-Python

The Python implementation uses the same pattern as other implementations.

- **src/main/python/** contains:
  - Hand-written primitive implementations (`hydra/lib/`)
  - DSL utilities (`hydra/dsl/`)
  - Language-specific parsers and extensions

- **src/gen-main/python/** contains:
  - Generated Python code from Hydra DSL sources
  - Core types (`hydra/core.py`)
  - Graph and module structures (`hydra/graph.py`, `hydra/module.py`)
  - Type inference and checking (`hydra/inference.py`, `hydra/checking.py`)
  - Term transformations (`hydra/reduction.py`, `hydra/rewriting.py`, `hydra/hoisting.py`)
  - Generated via `writePython` in hydra-ext

- **src/gen-test/python/** contains:
  - Generated test suite ensuring parity with Haskell, Java, Python, Scala, and Lisp
  - Generation tests (terms generated to Python and executed)

See [Hydra-Python README](https://github.com/CategoricalData/hydra/blob/main/hydra-python/README.md) for details.

## Related topics

- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md) -
  Detailed implementation guide including the bootstrap process
- [Testing](Testing) - Common test suite and language-specific testing
- [Concepts](Concepts) - Core concepts and design principles
