# Concepts

This page introduces the core concepts and design principles of Hydra. It combines the formal model from the [LambdaGraph paper](https://bit.ly/lg-kgc2024) with practical implementation details from the codebase.

## Prerequisites

**Recommended background:**
- Familiarity with typed functional programming (OCaml, Haskell, Scala, or similar)
- Basic understanding of lambda calculus and type systems
- Knowledge of algebraic data types (sum types, product types)

**Helpful but not required:**
- Experience with System F or Hindley-Milner type inference
- Familiarity with property graphs or RDF
- Understanding of hypergraphs

**If you're new to these topics**, don't worry - this page explains Hydra's concepts from first principles. You may want to reference external resources on lambda calculus and type theory as needed.

## Overview

Hydra is built on a fundamental principle: **programs are graphs, and graphs are programs**. This is made possible through an isomorphism between labeled [hypergraphs](https://en.wikipedia.org/wiki/Hypergraph) and [typed lambda calculus](https://en.wikipedia.org/wiki/Typed_lambda_calculus), formalized in the [LambdaGraph](https://bit.ly/lg-kgc2024) data model.

Unlike traditional graph data models which treat computation and data as separate concerns, Hydra deeply integrates them. You can embed computational elements within a graph (creating what are sometimes called *computational knowledge graphs*), and conversely, represent programs as graph structures that can be queried, transformed, and analyzed like data.

## Core data structures

### Type

A `Type` represents the structure and constraints of data. Hydra's type system is based on [System F](https://en.wikipedia.org/wiki/System_F) (polymorphic lambda calculus) and includes:

- **Literal types**: Integers, floats, strings, booleans, binary
- **Algebraic types**:
  - **Product types**: Records (labeled tuples) and tuples (unlabeled products)
  - **Sum types**: Unions (labeled sums) and sums (unlabeled alternatives)
  - **Either types**: A special case providing left/right choice
- **Function types**: Arrow types `A → B`
- **Variable types**: Type variables for polymorphism
- **Application types**: Type-level application for higher-kinded types
- **Forall types**: Universal quantification `∀α.T` (System F polymorphism)
- **Collection types**: Lists, sets, optional values, maps
- **Nominal types**: Named type references

Types are defined in [Hydra/Sources/Kernel/Types/Core.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Core.hs) and code-generated into all implementations.

**Key insight**: In Hydra, types can themselves be represented as terms (using the "types as terms" encoding), allowing type-level computation and metaprogramming.

**See also:**
- [DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/src/dsl-guide.md) - How to construct types using the Types DSL
- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/src/implementation.md#type-modules) - Type module organization details

### Term

A `Term` represents data or computation. It is the fundamental value type in Hydra. Terms mirror the structure of types:

- **Literals**: Concrete values (42, "hello", true, 3.14)
- **Algebraic terms**:
  - **Records**: Labeled tuples like `{name: "Alice", age: 30}`
  - **Injections**: Tagged union values
  - **Tuples and Sums**: Unlabeled variants
  - **Either terms**: Left or right values
- **Functions**:
  - **Lambda abstractions**: `λx.body`
  - **Primitive references**: Built-in functions
  - **Eliminations**: Pattern matching (projections, case statements)
- **Applications**: Function application `f x`
- **Variables**: Named references
- **Let bindings**: Local definitions
- **Type abstractions/applications**: System F polymorphism at the term level
- **Annotated terms**: Terms with metadata
- **Wrapped/unwrapped terms**: Nominal type wrappers

The complete definition is in the `Term` union type in [Core.hs:427](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Core.hs#L427).

**See also:**
- [DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/src/dsl-guide.md) - How to construct terms using the Terms DSL
- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/src/implementation.md#primitives) - Writing terms with primitive functions

### Element

An `Element` is a named binding in a graph, consisting of:
- A **name** (unique identifier)
- A **term** (the data or computation)
- Optional **metadata** (documentation, annotations)

Elements are the basic units of a graph, representing definitions like type declarations, function definitions, or data instances.

### Graph

A `Graph` is a collection of elements along with an environment:

```haskell
record [
  "elements">: map Name Binding,
  "environment">: map Name (optional Term),
  "types">: map Name TypeScheme,
  "body">: Term,
  "primitives">: map Name Primitive,
  "schema">: optional Graph
]
```

Key components:
- **Elements**: Named bindings (name/term pairs)
- **Environment**: Lambda and let-binding context
- **Types**: Type schemes for elements (supporting polymorphism)
- **Primitives**: Built-in functions with native implementations
- **Schema**: Every graph has an associated schema graph (which may be itself)

Graphs are defined in [Hydra/Sources/Kernel/Types/Graph.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Graph.hs).

**Relation to hypergraphs**: LambdaGraph formalizes how typed lambda terms map to hypergraphs. Each term becomes a hyperedge with typed ports. Records and tuples become hyperedges with multiple ports, not just binary edges. This is how Hydra generalizes property graphs to support n-ary relationships naturally.

### Module

A `Module` is an organizational unit consisting of:
- A **namespace** (e.g., `hydra.core`)
- A collection of **elements**
- **Dependencies** on other modules (term-level and type-level)
- Optional **description**

Modules provide namespacing and dependency management. The Hydra kernel is organized into modules like `hydra.core`, `hydra.graph`, `hydra.coders`, etc.

## Type system and inference

### System F foundation

Hydra's type system is based on **System F** (second-order polymorphic lambda calculus), which extends simply-typed lambda calculus with:
- **Universal quantification**: `∀α.T` allows types to be parameterized by other types
- **Type abstraction**: `Λα.e` introduces type parameters
- **Type application**: `e[T]` instantiates type parameters

This provides the foundation for parametric polymorphism (generics), enabling code reuse while maintaining type safety.

### Type schemes and Hindley-Milner

For practical type inference, Hydra uses **type schemes** with **Hindley-Milner** style inference:

- **Type schemes**: `∀α₁...αₙ.T` generalize types over multiple variables
- **Let-polymorphism**: Variables bound by `let` can be polymorphic
- **Lambda-monomorphism**: Lambda parameters have monomorphic types
- **Unification**: Type inference uses Robinson's unification algorithm
- **Substitution**: Type variables are substituted with concrete types

The inference engine is implemented in [Hydra/Sources/Kernel/Terms/Inference.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Inference.hs).

**Key feature**: Hydra supports bidirectional type inference, where type information flows both from the outside in (checking) and inside out (synthesis).

#### Typeclass constraint inference

Hydra implements limited typeclass inference for `Eq` and `Ord` constraints. Rather than requiring manual annotations, the inference engine automatically discovers constraints from usage:

- **Map keys**: Using a type variable as a `Map` key generates an `Ord` constraint
- **Set elements**: Using a type variable as a `Set` element generates an `Ord` constraint
- **Constraint propagation**: When type variables are unified, constraints transfer to the resulting type

For example, a function like `topologicalSort :: [Pair t t] -> TopSortResult t` automatically infers `Ord t` because the implementation uses `Map t` internally.

Constraints are tracked in the `InferenceContext` and propagated through substitution in [Hydra/Sources/Kernel/Terms/Unification.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Unification.hs). The Haskell code generator emits these constraints in function signatures (e.g., `Ord t0 =>`), while other target languages handle them appropriately (Java uses `Comparable<T>` bounds).

## Computation

### The Flow Monad

Computation in Hydra is represented using the `Flow` monad:

```haskell
Flow s a  -- A computation in state s producing value a
```

The Flow monad provides:
- **State management**: Tracking the current graph context
- **Error handling**: Propagating failures through computations
- **Logging**: Recording traces of evaluation
- **Memoization**: Caching intermediate results

All core Hydra operations (term reduction, type inference, encoding, decoding) operate within the Flow monad.

### Primitives

**Primitives** are built-in functions with native implementations in each target language. They bridge the gap between Hydra's abstract computation model and concrete execution.

Each primitive has:
- A **name** (e.g., `hydra.lib.lists.map`)
- A **type signature** (type scheme)
- **Native implementations** in Haskell, Java, Python

Primitives are defined in:
- **Type definitions**: [Hydra/Sources/Libraries.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Libraries.hs)
- **Haskell implementation**: [Hydra/Lib](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Lib)
- **Java implementation**: [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/main/java/hydra/lib)
- **Python implementation**: [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/main/python/hydra/lib)

Examples include list operations (`map`, `filter`, `fold`), string operations, arithmetic, comparison, and logical operations.

### Reduction and evaluation

**Reduction** (also called evaluation) is the process of simplifying terms to their normal forms. Hydra implements several reduction strategies:

- **Beta reduction**: `(λx.e) v → e[x := v]` (function application)
- **Let reduction**: Substituting let-bound variables
- **Primitive application**: Invoking native functions
- **Eliminations**: Record projection, case analysis, tuple projection

The reduction engine is in [Hydra/Sources/Kernel/Terms/Reduction.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms/Reduction.hs).

## Transformations

### Coders: bidirectional transformations

A **Coder** is a bidirectional transformation between two representations:

```haskell
Coder s1 s2 t1 t2 v1 v2
```

Where:
- `s1`, `s2`: Source and target state types (contexts)
- `t1`, `t2`: Source and target type representations
- `v1`, `v2`: Source and target value representations

A coder consists of:
- **Encoder**: `v1 → Flow s2 v2` (maps values from source to target)
- **Decoder**: `v2 → Flow s1 v1` (maps values from target to source)

Coders enable data transformation pipelines. For example:
- Avro ↔ Hydra ↔ Protobuf
- JSON ↔ Hydra ↔ RDF
- Haskell ↔ Hydra ↔ Java

Coders are defined in [Hydra/Sources/Kernel/Types/Coders.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types/Coders.hs).

### Adapters: type-aware transformations

An **Adapter** is a more sophisticated transformation that also transforms types:

```haskell
Adapter s1 s2 t1 t2 v1 v2
```

Unlike coders, adapters can change the structure of types, not just serialize values. They enable:
- **Schema evolution**: Adapting data to new schemas
- **Language mapping**: Translating between type systems with different features
- **Data integration**: Combining data from heterogeneous sources

**Symmetry**: A `SymmetricAdapter s t v` is a special case where source and target use the same state, type, and value representations.

### Conformance preservation

An important property of transformations in Hydra is **conformance preservation**: if a term `t` has type `T`, then encoding and decoding `t` through a coder produces a term that still conforms to the transformed type.

This ensures type safety is maintained across language boundaries, which is critical for heterogeneous environments like Apache TinkerPop.

## Property graphs and hypergraphs

### Algebraic property graphs

Hydra traces its origins to **Algebraic Property Graphs** (APG), which generalize traditional property graphs:

- **Traditional property graph**: Vertices and binary edges (out-vertex, in-vertex) with properties
- **Hypergraph**: Vertices and n-ary hyperedges with typed ports
- **Algebraic Property Graph**: Strongly-typed hypergraph where records naturally map to hyperedges

In Hydra/APG, a record type with fields maps to a hyperedge with ports. This bridges enterprise data formats (SQL, Avro, Protobuf) with graphs naturally, without artificial decomposition into binary edges.

### Property graph mappings

For compatibility with systems like Apache TinkerPop that use binary edges, Hydra provides a **property graph mapping** language defined in [hydra/pg/mapping](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Pg/Mapping.hs).

Mappings are expressed as **annotations on source schemas**:
- `@id`: Specifies vertex/edge identity
- `@label`: Specifies vertex/edge label
- `@outVertex`, `@inVertex`: Specifies incident vertices
- `@key`, `@value`: Specifies property keys and values

**See also:**
- [Property Graphs](Property-graphs.md) - Detailed mapping language, annotation format, and schemas

### RDF and semantic web

Hydra also supports RDF triples and SHACL shapes, providing an alternative graph representation. The relationship between LambdaGraph and RDF is formalized in the paper:

- **RDF as a special case**: RDF triples are hyperedges with three ports (subject, predicate, object)
- **Literals vs. IRIs**: LambdaGraph's richer type system extends RDF's simple literal types
- **Named graphs**: Hydra's modules correspond to named graphs in RDF

RDF support is in [Hydra/Ext/Sources/Rdf](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources/Rdf).

## Implementation architecture

### Bootstrapping strategy

Hydra uses a **self-hosting** or **bootstrapping** architecture:

1. **DSL sources** written in Haskell DSL define the kernel and extended features
2. **Code generation** uses Hydra's own coders to translate DSL to target languages
3. **Native implementation** in each language provides primitives and runtime
4. **Generated code** forms the bulk of each implementation

This ensures:
- **Parity**: All implementations share the same core logic
- **Maintainability**: Update one source, regenerate all implementations
- **Consistency**: The common test suite (also code-generated) verifies identical behavior

### Directory organization

The codebase follows a clear separation:

**Kernel sources** (DSL-based, code-generated):
- [Hydra/Sources/Kernel/Types](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Types): Core type system
- [Hydra/Sources/Kernel/Terms](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Kernel/Terms): Term operations (inference, reduction, rewriting)
- [Hydra/Sources/Test](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Sources/Test): Common test suite

**Extended sources** (DSL-based, code-generated):
- [Hydra/Ext/Sources](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext/Sources): Language coders, models, tools

**Native implementations**:
- [Hydra/Lib](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Lib) (Haskell primitives)
- [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/main/java/hydra/lib) (Java primitives)
- [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/main/python/hydra/lib) (Python primitives)

**Generated code**:
- Haskell: [src/gen-main/haskell](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/gen-main/haskell)
- Java: [src/gen-main/java](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/gen-main/java)
- Python: [src/gen-main/python](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/gen-main/python)

**See also:**
- [Code organization](Code-organization.md) - src/main vs src/gen-main pattern explained
- [Hydra developers](Developers.md) - Source organization and release process
- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/src/implementation.md) - Detailed guide to working with the codebase

### DSLs for source definitions

Writing Hydra code in the DSL uses builder functions from:
- [Hydra/Dsl/Types.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Types.hs): Type construction
- [Hydra/Dsl/Terms.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Terms.hs): Term construction
- [Hydra/Dsl/Expect.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Expect.hs): Term decoding

Example type definition:
```haskell
def "Person" $
  doc "A person with a name and age" $
  record [
    "name">: string,
    "age">: int32]
```

## Key design principles

1. **Graphs are programs, programs are graphs**: The fundamental isomorphism that enables computational knowledge graphs and graph-structured code

2. **Strong typing everywhere**: System F polymorphism with Hindley-Milner inference ensures type safety while enabling generic programming

3. **Bidirectionality**: Transformations (coders/adapters) work in both directions, enabling round-tripping

4. **Language parity**: The bootstrapping architecture ensures identical behavior across Haskell, Java, Python implementations

5. **Hypergraph generalization**: N-ary records map naturally to hyperedges, avoiding artificial decomposition

6. **Primitives as bridges**: Built-in functions connect abstract computation to concrete execution

7. **Metadata and annotations**: Types and terms carry rich metadata for documentation, validation, and transformation hints

## Further reading

- [LambdaGraph paper](https://bit.ly/lg-kgc2024): Formal specification and theoretical foundations
- [Testing](https://github.com/CategoricalData/hydra/wiki/Testing): Common test suite architecture
- [Property graphs](https://github.com/CategoricalData/hydra/wiki/Property-graphs): Property graph mappings and annotations
- [Hydra developers](https://github.com/CategoricalData/hydra/wiki/Hydra-developers): Source code organization and development guide
- [Main README](https://github.com/CategoricalData/hydra): Project overview and use cases
- [Demo video](https://drive.google.com/file/d/1p2R6WWc1cW02eb7O8l-4cV1htDb84Y43/view): Visual walkthrough of Hydra features
- [Design document](https://bit.ly/hydra-design-doc): Original design rationale
