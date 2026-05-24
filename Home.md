Welcome to the Hydra wiki!

> **Where docs live.** This wiki is for user-facing documentation that explains Hydra's design as it is:
> conceptual framing, the LambdaGraph data model, property-graph and RDF design, release policy. Procedural
> recipes, implementation-level details, build-system mechanics, and troubleshooting live in
> [`docs/`](https://github.com/CategoricalData/hydra/tree/main/docs). Provisional material — sketches,
> in-flight proposals — belongs in issues or branch plans, not here.

## Documentation

- **[Main README](https://github.com/CategoricalData/hydra)** - Project overview and getting started
- **[[Concepts]]** - Core concepts, type system, and design principles
- **[[Inference]]** - Type inference and checking: HM together with elaboration to System F
- **[DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide.md)** -
  Comprehensive guide to Hydra's domain-specific languages
- **[Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md)** -
  Detailed implementation guide covering type modules, DSLs, primitives, and coders
- **[[Coding style]]** - Guiding principles and coding conventions
- **[[Code organization]]** - The `packages/`, `heads/`, `dist/` layout used across Hydra packages
- **[Developer Recipes](https://github.com/CategoricalData/hydra/blob/main/docs/recipes/index.md)** -
  Step-by-step guides for common development tasks
- **[[Property graphs]]** - Property graph data model, GraphSON, GQL, mapping language
- **[[RDF]]** - RDF, SHACL, and OWL support
- **[[Testing]]** - Common test suite and language-specific testing
- **Wiki pages** (see sidebar) - Release process and feature documentation

## Package documentation

- [Hydra-Kernel](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-kernel) -
  Language-independent kernel types, terms, and DSL sources
- [Hydra-Haskell](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-haskell) -
  Haskell coder (DSL sources + generated Haskell coder output)
- [Hydra-Java](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-java) -
  Java coder DSL sources (Haskell-based)
- [Hydra-Python](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-python) -
  Python coder DSL sources (Haskell-based)
- [Hydra-Scala](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-scala) -
  Scala coder DSL sources + sbt build
- [Hydra-Lisp](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-lisp) -
  Lisp coder DSL sources (Clojure, Scheme, Common Lisp, Emacs Lisp)
- [Hydra-Ext](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-ext) -
  Extension coders (Avro, Protobuf, GraphQL, C++, Go, Rust, TypeScript, ...)
- [Hydra-PG](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-pg) -
  Property graph models and coders
- [Hydra-RDF](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-rdf) -
  RDF, SHACL, and OWL models
- [Hydra-Coq](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-coq) -
  Coq code generation
- [Hydra-JavaScript](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-javascript) -
  JavaScript coder DSL sources (in progress)

## Runtime heads

- [`heads/haskell/`](https://github.com/CategoricalData/hydra/tree/main/heads/haskell) - Haskell runtime, exec binaries, sync scripts
- [`heads/java/`](https://github.com/CategoricalData/hydra/tree/main/heads/java) - Java runtime (primitives, DSL, utils)
- [`heads/python/`](https://github.com/CategoricalData/hydra/tree/main/heads/python) - Python runtime (primitives, DSL, pyproject.toml)
- [`heads/scala/`](https://github.com/CategoricalData/hydra/tree/main/heads/scala) - Scala runtime (primitives, bootstrapping host)
- [`heads/lisp/`](https://github.com/CategoricalData/hydra/tree/main/heads/lisp) - Per-dialect Lisp runtimes (clojure, scheme, common-lisp, emacs-lisp)

## Generated output

- [`dist/json/`](https://github.com/CategoricalData/hydra/tree/main/dist/json) - JSON kernel modules (always checked in)
- [`dist/haskell/`](https://github.com/CategoricalData/hydra/tree/main/dist/haskell) - Generated Haskell kernel and per-package coders (`hydra-haskell`, `hydra-java`, `hydra-python`, `hydra-scala`, `hydra-lisp`, `hydra-pg`, `hydra-rdf`, `hydra-ext`, `hydra-coq`, ...)
- [`dist/java/`](https://github.com/CategoricalData/hydra/tree/main/dist/java) - Generated Java kernel
- [`dist/python/`](https://github.com/CategoricalData/hydra/tree/main/dist/python) - Generated Python kernel
- [`dist/scala/`](https://github.com/CategoricalData/hydra/tree/main/dist/scala) - Generated Scala kernel
- [`dist/clojure/`](https://github.com/CategoricalData/hydra/tree/main/dist/clojure), [`dist/scheme/`](https://github.com/CategoricalData/hydra/tree/main/dist/scheme), [`dist/common-lisp/`](https://github.com/CategoricalData/hydra/tree/main/dist/common-lisp), [`dist/emacs-lisp/`](https://github.com/CategoricalData/hydra/tree/main/dist/emacs-lisp) - Per-dialect Lisp kernels