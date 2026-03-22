This page is for developers of Hydra itself. See [Contributors](https://github.com/CategoricalData/hydra/graphs/contributors).

**See also:**
- [Developer Recipes](https://github.com/CategoricalData/hydra/tree/main/docs/recipes) - Step-by-step guides for common development tasks, including creating new Hydra implementations

## Source code organization

Haskell is Hydra's bootstrapping language. The Hydra kernel and much of its extended functionality is written in a Haskell-based domain-specific language (DSL), then code-generated into Haskell, Java, and Python. The source code is organized by functional concern into several categories:

### Kernel sources (hydra-haskell)

The [Hydra/Sources](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources) directory contains DSL-based definitions that are code-generated into all implementations:

* **[Kernel/Types](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types)**: Core type system definitions
  * [Core.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Core.hs) - Fundamental types (`Type`, `Term`, `Element`, etc.)
  * [Graph.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Graph.hs) - Graph and module definitions
  * [Coders.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Coders.hs) - Bidirectional transformation types
  * And others for AST, constraints, workflows, etc.

* **[Kernel/Terms](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms)**: Term-level operations
  * [Inference.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Inference.hs) - Type inference
  * [Rewriting.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Rewriting.hs) - Term rewriting and transformation
  * [Reduction.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Reduction.hs) - Term reduction/evaluation
  * Subdirectories for [Adapt](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Adapt), [Encode](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Encode), [Decode](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Decode), [Extract](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Extract), etc.

* **[Haskell](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Haskell)**: Haskell language support (AST, coder, serialization)

* **[Json](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Json)** and **[Yaml](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Yaml)**: Data format support

* **[Test](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test)**: Cross-language test suites
  * [TestSuite.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/TestSuite.hs) - Common test cases for all implementations
  * [Inference](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test/Inference) - Type inference test cases

* **[Libraries.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Libraries.hs)**: Hydra standard library definitions

These sources are code-generated into:
* Haskell: [src/gen-main/haskell](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/gen-main/haskell)
* Java: [hydra-java/src/gen-main/java](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/gen-main/java)
* Python: [hydra-python/src/gen-main/python](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/gen-main/python)

### Extended sources (hydra-ext)

The [Hydra/Ext/Sources](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources) directory contains DSL-based definitions for language coders, data format adapters, and domain-specific models:

* **Language coders**: [Avro](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Avro), [Java](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Java), [Python](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Python), [Scala](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Scala), [Protobuf](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Protobuf), and many others
* **Property graphs**: [Pg](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Pg) (includes TinkerPop support)
* **Semantic web**: [Rdf](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Rdf), [Shacl](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Shacl), [Owl](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Owl)
* **Query languages**: [GraphQL](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Graphql), [Cypher](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Cypher), [SQL](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Sql)

### DSLs and primitives

To write source definitions, use the DSLs in [Hydra/Dsl](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Dsl):
* [Types.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Types.hs) - Type construction DSL
* [Terms.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Terms.hs) - Term construction DSL
* [Expect.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Expect.hs) - Term decoding DSL
* Generated DSL modules ([Hydra/Dsl](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/gen-main/haskell/Hydra/Dsl) in gen-main) - Auto-generated constructors, accessors, and updaters for all Hydra types. Also generated into Java (`hydra.dsl.*`) and Python (`hydra.dsl.*`).

See the [DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide.md) for comprehensive documentation.

Primitive functions (built-ins) are implemented natively in each language:
* Haskell: [Hydra/Lib](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Lib)
* Java: [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/main/java/hydra/lib)
* Python: [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/main/python/hydra/lib)

## Releases

See the [Release process](Release-process) page for detailed instructions on releasing Hydra-Haskell, Hydra-Java, and Hydra-Python.