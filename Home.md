Welcome to the Hydra wiki!

> **Where docs live.** This wiki is for user-facing documentation that explains Hydra's design as it is:
> conceptual framing, the LambdaGraph data model, property-graph and RDF design, release policy. Procedural
> recipes, implementation-level details, build-system mechanics, and troubleshooting live in
> [`docs/`](https://github.com/CategoricalData/hydra/tree/main/docs). Provisional material — sketches,
> in-flight proposals — belongs in issues or branch plans, not here.

## Documentation

- **[Main README](https://github.com/CategoricalData/hydra)** - Project overview and getting started
- **[[Concepts]]** - Core concepts, type system, and design principles
- **[[Textual syntax by example|Textual-syntax-by-example]]** - Learn to read and write Hydra types and terms in the native syntax, by example
- **[[Design rationale|Design]]** - Why Hydra is the way it is: settled design decisions and their reasoning
- **[[Design lineage|Design-lineage]]** - How the implementation relates to Hydra's original 2021 design document: what changed, and what did not
- **[[Packaging]]** - The packaging model: packages, modules, definitions, and entity metadata
- **[[Inference]]** - Type inference and checking: HM together with elaboration to System F
- **[[Type classes|Type-classes]]** - The built-in classes (`equality`, `numeric`, `ordering`) and how constrained code maps to hosts without native type classes
- **[[Effects]]** - The `effect<t>` type constructor, effect libraries (`hydra.core.lib.files`, `hydra.core.lib.system`), and effectful testing
- **[[Regular expressions|Regular-expressions]]** - The `hydra.core.lib.regex` primitives and their translingual pattern syntax
- **[DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide.md)** -
  Full guide to Hydra's domain-specific languages
- **[Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md)** -
  Detailed implementation guide covering type modules, DSLs, primitives, and coders
- **[[Coding style]]** - Guiding principles and coding conventions
- **[[Contributing]]** - Contributor entry point, development expectations, and pull request guidance
- **[[Code organization]]** - The `packages/`, `heads/`, `overlay/`, `dist/` layout used across Hydra packages
- **[Developer Recipes](https://github.com/CategoricalData/hydra/blob/main/docs/recipes/index.md)** -
  Step-by-step guides for common development tasks
- **[[Language support]]** - How well-supported each target language is: tiers, heads, authoring, publishing
- **[[Property graphs]]** - Property graph data model, GraphSON, GQL, mapping language
- **[[RDF]]** - RDF, SHACL, and OWL support
- **[[Knowledge representation in Hydra|Knowledge-representation-in-Hydra]]** - How Hydra relates to OWL, RDFS, and SHACL: what is available today, what is in development, and how Hydra differs
- **[[Release-policy]]** - Release meaning, versioning scheme, and where Hydra is published
- **[[Releases]]** - Published package registries and historical release index
- **[[Security]]** - Security posture, dependency surface, vulnerability reporting, and provenance
- **[[Testing]]** - Hydra-kernel test suite and language-specific testing
- **[[Benchmarking]]** - Cross-host performance benchmarking infrastructure and how to run it

## Package documentation

- [Hydra-Kernel](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-kernel) -
  Language-independent kernel types, terms, and sources (textual `.hydra` plus DSL)
- [Hydra-Build](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-build) -
  Hydra's build system, promoted into Hydra
- [Hydra-Haskell](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-haskell) -
  Haskell coder (DSL sources + generated Haskell coder output)
- [Hydra-Java](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-java) -
  Java coder DSL sources (authored in Java)
- [Hydra-Python](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-python) -
  Python coder DSL sources (authored in Python)
- [Hydra-Scala](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-scala) -
  Scala coder DSL sources + sbt build
- [Hydra-JVM](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-jvm) -
  Common JVM support shared by hydra-java, hydra-scala, and hydra-clojure
- [Hydra-Lisp](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-lisp) -
  Lisp coder DSL sources (Clojure, Scheme, Common Lisp, Emacs Lisp)
- [Hydra-Ext](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-ext) -
  Extension coders (Avro, Protobuf, GraphQL, C++, ...)
- [Hydra-PG](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-pg) -
  Property graph models and coders
- [Hydra-RDF](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-rdf) -
  RDF, SHACL, and OWL models
- [Hydra-Rocq](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-rocq) -
  Rocq code generation
- [Hydra-TypeScript](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-typescript) -
  TypeScript coder DSL sources (full implementation, #126)
- [Hydra-Go](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-go) -
  Go coder DSL sources (head bud — generator works, runtime partial; not yet test-suite green)
- [Hydra-Wasm](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-wasm) -
  WebAssembly target (in progress)
- [Hydra-Bench](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-bench) -
  Synthetic workloads for cross-host inference benchmarking

## Runtime heads

- [`heads/haskell/`](https://github.com/CategoricalData/hydra/tree/main/heads/haskell) - Haskell runtime, exec binaries, sync scripts
- [`heads/java/`](https://github.com/CategoricalData/hydra/tree/main/heads/java) - Java runtime (primitives, DSL, utils)
- [`heads/python/`](https://github.com/CategoricalData/hydra/tree/main/heads/python) - Python runtime (primitives, DSL, pyproject.toml)
- [`heads/scala/`](https://github.com/CategoricalData/hydra/tree/main/heads/scala) - Scala runtime (primitives, bootstrapping host)
- [`heads/lisp/`](https://github.com/CategoricalData/hydra/tree/main/heads/lisp) - Per-dialect Lisp runtimes (clojure, scheme, common-lisp, emacs-lisp)
- [`heads/typescript/`](https://github.com/CategoricalData/hydra/tree/main/heads/typescript) - TypeScript runtime (#126)
- [`heads/go/`](https://github.com/CategoricalData/hydra/tree/main/heads/go) - Go runtime (head bud)
- [`heads/wasm/`](https://github.com/CategoricalData/hydra/tree/main/heads/wasm) - WebAssembly runtime (in progress)

## Generated output

- [`dist/json/`](https://github.com/CategoricalData/hydra/tree/main/dist/json) - JSON kernel modules (always checked in; canonical interchange format)
- [`dist/haskell/`](https://github.com/CategoricalData/hydra/tree/main/dist/haskell) - Generated Haskell kernel and per-package coders (`hydra-haskell`, `hydra-java`, `hydra-python`, `hydra-scala`, `hydra-lisp`, `hydra-pg`, `hydra-rdf`, `hydra-ext`, `hydra-rocq`, `hydra-typescript`, `hydra-wasm`, ...)
- [`dist/java/`](https://github.com/CategoricalData/hydra/tree/main/dist/java) - Generated Java kernel
- [`dist/python/`](https://github.com/CategoricalData/hydra/tree/main/dist/python) - Generated Python kernel
- [`dist/scala/`](https://github.com/CategoricalData/hydra/tree/main/dist/scala) - Generated Scala kernel
- [`dist/typescript/`](https://github.com/CategoricalData/hydra/tree/main/dist/typescript) - Generated TypeScript kernel
- [`dist/go/`](https://github.com/CategoricalData/hydra/tree/main/dist/go) - Generated Go kernel (head bud — kernel only)
- [`dist/clojure/`](https://github.com/CategoricalData/hydra/tree/main/dist/clojure), [`dist/scheme/`](https://github.com/CategoricalData/hydra/tree/main/dist/scheme), [`dist/common-lisp/`](https://github.com/CategoricalData/hydra/tree/main/dist/common-lisp), [`dist/emacs-lisp/`](https://github.com/CategoricalData/hydra/tree/main/dist/emacs-lisp) - Per-dialect Lisp kernels

Only `dist/json/` and `dist/haskell/` are tracked in git; the rest are regenerated from `dist/json/` on demand via `bin/sync.sh`.
