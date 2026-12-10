# Concepts

This page introduces the core concepts and design principles of Hydra.
It combines the formal model from the
[LambdaGraph presentation](https://bit.ly/lg-kgc2024)
with practical implementation details from the codebase.

## Prerequisites

**Recommended background:**
- Familiarity with typed functional programming (OCaml, Haskell, Scala, or similar)
- Basic understanding of lambda calculus and type systems
- Knowledge of algebraic data types (sum types, product types)

**Helpful but not required:**
- Experience with System F or Hindley-Milner type inference
- Familiarity with property graphs or RDF
- Understanding of hypergraphs

**If you're new to these topics**, don't worry - this page explains Hydra's concepts from first principles.
You may want to reference external resources on lambda calculus and type theory as needed.

## Overview

Hydra is built on a fundamental principle: **programs are graphs, and graphs are programs**.
This is made possible through an isomorphism between labeled
[hypergraphs](https://en.wikipedia.org/wiki/Hypergraph) and
[typed lambda calculus](https://en.wikipedia.org/wiki/Typed_lambda_calculus),
formalized in the [LambdaGraph](https://bit.ly/lg-kgc2024) data model.

Unlike traditional graph data models which treat computation and data as separate concerns,
Hydra deeply integrates them.
You can embed computational elements within a graph
(creating what are sometimes called *computational knowledge graphs*),
and conversely, represent programs as graph structures
that can be queried, transformed, and analyzed like data.

### The LambdaGraph isomorphism

The Curry-Howard isomorphism gives programming languages a bridge to logic;
LambdaGraph extends that bridge to graphs.
Knowledge engineering and programming-language theory each have substantial toolkits
for representing structure, validating it, and reasoning over it,
but the two have developed largely in parallel.
LambdaGraph identifies their objects: schemas are graphs are types,
instances are graphs are terms — so each field's toolkit becomes applicable in the other's territory.
The practical consequence is that domain-modeling languages like Protobuf, Avro, JSON Schema, and GraphQL —
which were designed as serialization formats or API languages —
gain an interoperable peer with the structural depth of an ontology
and the leanness of a code-generated interchange schema.

LambdaGraph defines an irreducible formal core, *λG-Core*, comprising the term
and type grammar — the data model on which everything else is built.
Hydra's `hydra.core.model` module is its implementation; the algorithms over it
(inference, checking, reduction, rewriting) live in the surrounding kernel
modules (`hydra.core.inference`, `hydra.core.checking`, `hydra.core.reduction`,
`hydra.core.rewriting`).

### The Hydra kernel

The **Hydra kernel**, which is encapsulated in the `hydra-kernel` package,
defines Hydra's fundamental data types — `Type`, `Term`, `Graph`, `Module`, and
the rest — as well as Hydra's fundamental programming logic, including inference
and checking, validation, rewriting, reduction, and the coder framework.
The kernel uses the Hydra language to define the Hydra language itself.

All other Hydra packages are peripheral: they give Hydra additional capabilities
like Haskell or Java support, RDF or property graph functionality, and so on.
None of them are required for Hydra to be Hydra; the kernel alone is.

This packaging is conventional — every Hydra package follows the same
DSL → JSON → consumers shape; what makes the kernel distinct is only that
everything else depends on it.

The kernel is organized as a set of modules under the `hydra.core.*` namespace:

- **`hydra.core.model`** — Hydra's central data model: `Term`, `Type`, `Literal`,
  `Function`, `Elimination`, and the other foundational variants.
- **`hydra.core.graph`** — `Graph`, `Element`, `Primitive`, `TypedTerm`.
- **`hydra.core.packaging`** — `Module`, `ModuleName`, dependency declarations.
- **`hydra.core.inference`**, **`hydra.core.checking`**, **`hydra.core.reduction`**,
  **`hydra.core.rewriting`** — the algorithms that operate on terms and types.
- **`hydra.core.coders`**, **`hydra.core.adapt`** — the bidirectional-transformation
  framework that every per-language coder builds on.
- **`hydra.core.validate.*`** — module-level validation rules.
- **`hydra.core.lib.*`** — the standard library of ~290 primitive functions across 21 namespaces.

### Translingual programming

Hydra is **translingual**: a program written once in any of Hydra's host
languages becomes available in every other supported language, with test-driven
guarantees that it behaves identically in all of them.

This is stronger than the usual sense of *polyglot* or *multi-language*. A
polyglot toolkit lets you write code in several languages and exchange data
between them; it doesn't translate the code itself. A transpiler typically goes
one source language to one target. Hydra goes one source to many, with each
host's view generated from a single Hydra-side definition and the common test
suite as the guarantee that they agree.

The kernel itself is the most thoroughly exercised translingual program — Hydra
defines its own data model and algorithms in Hydra, then generates the
implementation in every host. For the architecture that makes this work —
coders, generated code, the bootstrap pipeline — see
[Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md).

The current set of host languages — Haskell, Java, Python, Scala, four Lisp
dialects (Clojure, Scheme, Common Lisp, Emacs Lisp), TypeScript, and Go — is
the result of many factors rather than a deliberate selection: Haskell was the
starting point for its proximity to Hydra's intended syntax and semantics;
Python and Java came in via TinkerPop interoperability; Scala from an
unfinished head-bud at the project's earliest days; the Lisp dialects to test
whether one coder could generate several closely related languages (it can);
TypeScript and Go more recently for their reach. A future release is expected
to consolidate the lineup against industry needs.

## Core data structures

### Type

A `Type` represents the structure and constraints of data.
Hydra's type system is based on
[System F](https://en.wikipedia.org/wiki/System_F) (polymorphic lambda calculus) and includes:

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
- **Effect types**: `effect<t>`, marking a computation that performs host interaction when run (see [[Effects]])
- **Special types**: Unit (inhabited by a single value) and Void (uninhabited / bottom type)
- **Nominal types**: Named type references

Types are defined in
[Hydra/Sources/Kernel/Types/Core.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Types/Core.hs)
and code-generated into all implementations.

**Key insight**: In Hydra, types can themselves be represented as terms
(using the "types as terms" encoding),
allowing type-level computation and metaprogramming.

**See also:**
- [DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide.md) -
  How to construct types using the Types DSL
- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md#type-modules) -
  Type module organization details

Map keys must be orderable, by deliberate design — a total order gives every map a canonical
form that survives translation into any target. See
[Design rationale: Ordered map keys](Design#ordered-map-keys) for the reasoning.

### Term

A `Term` represents data or computation. It is the fundamental value type in Hydra. Terms mirror the structure of types:

- **Literals**: Concrete values (42, "hello", true, 3.14)
- **Algebraic terms**:
  - **Records**: Labeled tuples like `{name: "Alice", age: 30}`
  - **Injections**: Tagged union values
  - **Tuples and Sums**: Unlabeled variants
  - **Either terms**: Left or right values
- **Functions**:
  - **Function abstractions**: `λx.body`
  - **Primitive references**: Built-in functions
  - **Eliminations**: Pattern matching (projections, case statements)
- **Applications**: Function application `f x`
- **Variables**: Named references
- **Let bindings**: Local definitions
- **Type abstractions/applications**: System F polymorphism at the term level
- **Annotated terms**: Terms with metadata
- **Wrapped/unwrapped terms**: Nominal type wrappers

The complete definition is in the `Term` union type in
[Core.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Types/Core.hs)
(search for `term = define "Term"`).

**See also:**
- [DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide.md) -
  How to construct terms using the Terms DSL
- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md#primitives) -
  Writing terms with primitive functions

### Binding (element)

A **binding** is the standard lambda-calculus name for the right-hand side
of `let`: a name paired with a term and an optional type scheme. This is the
implementation-side name, matching the kernel's `Binding` record in `Core.hs`:

- A **name** (unique identifier).
- A **term** (the data or computation).
- An optional **type scheme**.

When we shift perspective and think of a program as a *graph* — in the
property-graph / LambdaGraph sense — the same kernel object is called an
**element**. Elements are the named entities of a graph; a property-graph
reader recognizes them as the labeled nodes that the edges connect. Hydra
uses "binding" when discussing terms and "element" when discussing graphs,
but the two names refer to the same `Binding` record.

The two perspectives reflect the term/graph correspondence at the heart of
LambdaGraph: a let-binding inside a term *is* an element of the graph that
term defines. At the module level, the analogous unit is a `Definition`
(either a `TermDefinition` or a `TypeDefinition`), which is what a `Module`
carries in its `definitions` list.

### Graph

A `Graph` is a flat lexical environment: a snapshot of every name in scope, mapped to
its bound term, type, and metadata. It is the inference context (what the paper calls
the "graph" the typechecker sees) and the runtime evaluation context.

```haskell
record [
  "boundTerms">:        map Name Term,         -- terms bound by all term variables in scope
  "boundTypes">:        map Name TypeScheme,   -- type schemes of all term variables in scope
  "classConstraints">:  map Name TypeVariableConstraints,  -- accumulated class constraints during inference
  "lambdaVariables">:   set Name,              -- term variables introduced by lambdas
  "metadata">:          map Name Term,         -- additional metadata bound to term variables
  "primitives">:        map Name Primitive,    -- all primitive functions and constants in scope
  "schemaTypes">:       map Name TypeScheme,   -- all schema (nominal-type) schemes in scope
  "typeVariables">:     set Name               -- type variables introduced by type lambdas
]
```

A graph distinguishes the two namespaces — term variables (whose bound terms live in
`boundTerms` and whose type schemes live in `boundTypes`) and type variables (tracked
in `typeVariables` and resolved against `schemaTypes`). Lambdas and type lambdas
contribute to `lambdaVariables` and `typeVariables` so the inference engine can
distinguish "introduced here" from "imported".

Graphs are defined in
[Hydra/Sources/Kernel/Types/Graph.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Types/Graph.hs).

**Relation to hypergraphs**: LambdaGraph formalizes how typed lambda terms map to hypergraphs.
Each term becomes a hyperedge with typed ports.
Records and tuples become hyperedges with multiple ports, not just binary edges.
This is how Hydra generalizes property graphs to support n-ary relationships naturally.

### Module

A `Module` is an organizational unit consisting of:
- A **namespace** (e.g., `hydra.core.model`)
- A collection of **definitions**
- **Dependencies** on other modules
- Optional **metadata** (documentation and lifecycle information)

Modules provide namespacing and dependency management, and are themselves grouped into packages.
For the full packaging model — packages, modules, definitions, and entity metadata — see [[Packaging]].
For the kernel's own module breakdown, see [The Hydra kernel](#the-hydra-kernel) above.

## Type system and inference

### System F foundation

Hydra's type system is based on **System F** (second-order polymorphic lambda calculus),
which extends simply-typed lambda calculus with:
- **Universal quantification**: `∀α.T` allows types to be parameterized by other types
- **Type abstraction**: `Λα.e` introduces type parameters
- **Type application**: `e[T]` instantiates type parameters

System F is the simplest polymorphic calculus expressive enough to type the
kernel's primitives and adapter framework, providing the foundation for
parametric polymorphism (generics) while keeping inference decidable.

### Type schemes and Hindley-Milner

For practical type inference, Hydra uses **type schemes** with **Hindley-Milner** style inference:

- **Type schemes**: `∀α₁...αₙ.T` generalize types over multiple variables
- **Let-polymorphism**: Variables bound by `let` can be polymorphic
- **Monomorphic lambdas**: Lambda parameters have monomorphic types
- **Unification**: Type inference uses Robinson's unification algorithm
- **Substitution**: Type variables are substituted with concrete types

Inference is HM together with **elaboration of untyped lambda terms into
fully-typed System F terms**, and it operates bidirectionally — `hydra.core.inference`
performs the synthesis half, `hydra.core.checking` performs the verification half.
See [[Inference]] for the full picture, including how the [graph](#graph) serves
as the inference context, what gets generalized, and how class constraints
propagate.

#### Type classes

A *type class* in Hydra is a named constraint attached to a type variable as a propagated tag.
The tag carries no runtime evidence; the kernel ships three built-in classes — `equality`, `numeric`,
and `ordering` — and inference discovers their constraints from usage (for example, a `Map` key
implies `ordering`, and `add` implies `numeric`).
The Haskell host emits the constraint in signatures (e.g. `Ord t0 =>`), while hosts without a native
type-class mechanism recover the behavior by dispatching structurally on the runtime value.

For the full treatment — the built-in classes, the inference interface, and how constrained
primitives and user code map into each target language — see [[Type-classes]].

## Computation

### Error handling and threaded state

Computation in Hydra uses `Either Error a` for error handling:

```haskell
Either Error a  -- A computation that may fail with an error in context
```

This provides:
- **Error handling**: failures propagate through computations with short-circuit semantics.
- **Diagnostic traces**: inference threads an `InferenceContext` record that
  carries the fresh-type-variable counter and the current subterm-path trace;
  when an error is constructed the trace is stamped onto it for root-to-leaf
  context.
- **Explicit state**: the inference graph (`Graph`) and `InferenceContext` are
  passed as explicit parameters, not hidden in a monad.

All core Hydra operations (term reduction, type inference, encoding, decoding) use this pattern.

### Primitives

**Primitives** are built-in functions with native implementations in each target language.
They bridge the gap between Hydra's abstract computation model and concrete execution.

Each primitive has:
- A **`PrimitiveDefinition`** — universal metadata: name (e.g.,
  `hydra.core.lib.lists.map`), description, type signature (`TermSignature`),
  optional long-form comments, related-primitive references,
  `isPure` / `isTotal` flags, version metadata (`availableSince`,
  `deprecatedSince`), and an optional `defaultImplementation` in pure
  Hydra terms.
- **Native implementations** in each target language, paired with the
  universal metadata into a `Primitive` record at host-side registration.

Primitives are defined in:
- **Canonical registry** (universal metadata, the source of truth):
  [Hydra/Sources/Kernel/Lib/](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Lib) —
  one `PrimitiveDefinition`-emitting module per `hydra.core.lib.<sub>` namespace.
- **Host-side bindings** (pairs each name with its native implementation):
  [Hydra/Core/Overlay/Haskell/Libraries.hs](https://github.com/CategoricalData/hydra/blob/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/Libraries.hs)
  (Haskell side), with analogous registries for Java and Python.
- **Haskell implementation**:
  [Hydra/Core/Overlay/Haskell/Lib](https://github.com/CategoricalData/hydra/tree/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/Lib)
- **Java implementation**:
  [hydra/core/overlay/java/lib](https://github.com/CategoricalData/hydra/tree/main/overlay/java/hydra-kernel/src/main/java/hydra/core/overlay/java/lib)
- **Python implementation**:
  [hydra/core/overlay/python/lib](https://github.com/CategoricalData/hydra/tree/main/overlay/python/hydra-kernel/src/main/python/hydra/core/overlay/python/lib)

Hydra ships ~290 primitives across 21 `hydra.core.lib.<sub>` namespaces:
`chars`, `effects`, `eithers`, `equality`, `files`, `hashing`, `lists`, `literals`, `logic`,
`maps`, `math`, `optionals`, `pairs`, `regex`, `sets`, `strings`, `system`, `text`. Examples include
list operations (`map`, `filter`, `foldl`), string operations, arithmetic,
comparison, logical operations, and (new in 0.17) effectful byte-level file I/O
and system interfaces (process execution, environment, clock). See
[`docs/hydra-lexicon.txt`](https://github.com/CategoricalData/hydra/blob/main/docs/hydra-lexicon.txt)
for the complete primitive catalog with type signatures.

### Reduction and evaluation

**Reduction** (also called evaluation) is the process of simplifying terms to their normal forms.
Hydra implements several reduction strategies:

- **Beta reduction**: `(λx.e) v → e[x := v]` (function application)
- **Let reduction**: Substituting let-bound variables
- **Primitive application**: Invoking native functions
- **Eliminations**: Record projection, case analysis, tuple projection

The reduction engine is in
[Hydra/Sources/Kernel/Terms/Reduction.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Terms/Reduction.hs).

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
- **Encoder**: `v1 → Context → Graph → Either Error v2` (maps values from source to target)
- **Decoder**: `v2 → Context → Graph → Either Error v1` (maps values from target to source)

Coders enable data transformation pipelines. For example:
- Avro ↔ Hydra ↔ Protobuf
- JSON ↔ Hydra ↔ RDF
- Haskell ↔ Hydra ↔ Java

Coders are defined in
[Hydra/Sources/Kernel/Types/Coders.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Types/Coders.hs).

### Adapters: type-aware transformations

An **Adapter** is a more sophisticated transformation that also transforms types:

```haskell
Adapter s1 s2 t1 t2 v1 v2
```

Unlike coders, adapters can change the structure of types, not just serialize values. They enable:
- **Schema evolution**: Adapting data to new schemas
- **Language mapping**: Translating between type systems with different features
- **Data integration**: Combining data from heterogeneous sources

**Symmetry**: A `SymmetricAdapter s t v` is a special case where source and target use the same state,
type, and value representations.

### Conformance preservation

An important property of transformations in Hydra is **conformance preservation**:
if a term `t` has type `T`, then encoding and decoding `t` through a coder produces a term
that still conforms to the transformed type.

This ensures type safety is maintained across language boundaries,
which is critical for heterogeneous environments like Apache TinkerPop.

## Property graphs and hypergraphs

Hydra treats three graph-modeling traditions as first-class targets: property
graphs (Apache TinkerPop and the broader Neo4j / openCypher / GQL ecosystem),
RDF (and the semantic-web stack: SHACL, OWL, ShEx), and GraphQL (schema and
query). Together these span the major traditions a translingual modeling
language has to address — graph databases, knowledge graphs, and API-shaped
graph data. Deep integration is feasible under the hypergraph model because
records map directly to hyperedges in each tradition; the same Hydra type can
project to all three.

### Algebraic property graphs

Hydra traces its origins to **Algebraic Property Graphs** (APG), which generalize traditional property graphs:

- **Traditional property graph**: Vertices and binary edges (out-vertex, in-vertex) with properties
- **Hypergraph**: Vertices and n-ary hyperedges with typed ports
- **Algebraic Property Graph**: Strongly-typed hypergraph where records naturally map to hyperedges

In Hydra/APG, a record type with fields maps to a hyperedge with ports.
N-ary hyperedges fit relational data (SQL rows) and record-shaped data of all
kinds (Avro, Protobuf, JSON, GraphQL, etc.) directly, without artificial
decomposition into binary edges.

### RDF and semantic web

Hydra also supports RDF triples and SHACL shapes, providing an alternative graph representation.
The relationship between LambdaGraph and RDF is formalized in the paper:

- **RDF as a special case**: RDF triples are hyperedges with three ports (subject, predicate, object)
- **Literals vs. IRIs**: LambdaGraph's richer type system extends RDF's simple literal types
- **Named graphs**: Hydra's modules correspond to named graphs in RDF

See [[RDF]] for details on the type-to-SHACL and term-to-RDF mappings.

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
- **Consistency**: The hydra-kernel test suite (also code-generated) verifies identical behavior

### Directory organization

The codebase follows a clear separation:

**Kernel sources** (DSL-based, code-generated):
- [Hydra/Sources/Kernel/Types](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Types):
  Core type system
- [Hydra/Sources/Kernel/Terms](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Kernel/Terms):
  Term operations (inference, reduction, rewriting)
- [Hydra/Sources/Test](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-kernel/src/main/haskell/Hydra/Sources/Test):
  Hydra-kernel test suite

**Extended sources** (DSL-based, code-generated):
- [Hydra/Sources (hydra-pg)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-pg/src/main/haskell/Hydra/Sources):
  Property graph models and coders (Pg, Cypher, Tinkerpop, Graphviz)
- [Hydra/Sources (hydra-rdf)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-rdf/src/main/haskell/Hydra/Sources):
  RDF, SHACL, OWL, ShEx, and XML schema models
- [Hydra/Sources (hydra-ext)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-ext/src/main/haskell/Hydra/Sources):
  Long-tail extension coders (Avro, Protobuf, GraphQL, Cpp, Csharp, Parquet, Rust, SQL, Yaml, ...)
- [Hydra/Sources (hydra-typescript)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-typescript/src/main/haskell/Hydra/Sources/TypeScript):
  TypeScript coder (graduated from hydra-ext as a full head; see #126)
- [Hydra/Sources (hydra-go)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-go/src/main/haskell/Hydra/Sources):
  Go coder (head bud)
- [Hydra/Sources (hydra-rocq)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-rocq/src/main/haskell/Hydra/Sources):
  Rocq
- [Hydra/Sources (hydra-wasm)](https://github.com/CategoricalData/hydra/tree/main/packages/hydra-wasm/src/main/haskell/Hydra/Sources):
  WebAssembly (in progress)

**Native implementations**:
- [Hydra/Core/Overlay/Haskell/Lib](https://github.com/CategoricalData/hydra/tree/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/Lib)
  (Haskell primitives)
- [hydra/core/overlay/java/lib](https://github.com/CategoricalData/hydra/tree/main/overlay/java/hydra-kernel/src/main/java/hydra/core/overlay/java/lib)
  (Java primitives)
- [hydra/core/overlay/python/lib](https://github.com/CategoricalData/hydra/tree/main/overlay/python/hydra-kernel/src/main/python/hydra/core/overlay/python/lib)
  (Python primitives)

**Generated code**:
- JSON (language-neutral, checked in):
  [dist/json/hydra-kernel/src/main/json](https://github.com/CategoricalData/hydra/tree/main/dist/json/hydra-kernel/src/main/json)
- Haskell, Java, Python: generated locally by sync into `dist/haskell/hydra-kernel/src/main/haskell`,
  `dist/java/hydra-kernel/src/main/java`, and `dist/python/hydra-kernel/src/main/python` (not tracked in Git)

**See also:**
- [Code organization](Code-Organization) -
  packages/heads/dist pattern explained
- [Hydra developers](Developers) -
  Source organization and release process
- [Implementation](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md) -
  Detailed guide to working with the codebase

### DSLs for source definitions

Writing Hydra code in the DSL uses builder functions from:
- [Hydra/Core/Overlay/Haskell/Dsl/Types.hs](https://github.com/CategoricalData/hydra/blob/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/Dsl/Types.hs):
  Type construction
- [Hydra/Core/Overlay/Haskell/Dsl/Terms.hs](https://github.com/CategoricalData/hydra/blob/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/Dsl/Terms.hs):
  Term construction
- [Hydra/Core/Overlay/Haskell/AsTerm.hs](https://github.com/CategoricalData/hydra/blob/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/AsTerm.hs)
  and [Hydra/Core/Overlay/Haskell/AsType.hs](https://github.com/CategoricalData/hydra/blob/main/overlay/haskell/hydra-kernel/src/main/haskell/Hydra/Core/Overlay/Haskell/AsType.hs):
  Term and type decoding from JSON-like data

Example type definition:
```haskell
def "Person" $
  doc "A person with a name and age" $
  record [
    "name">: string,
    "age">: int32]
```

## Key design principles

1. **Graphs are programs, programs are graphs**: The fundamental isomorphism that enables
   computational knowledge graphs and graph-structured code

2. **Formal rigor as a north star**: Hydra aims at correctness that is *demonstrable*, not merely
   assumed — behavior that can be reasoned about and, ultimately, mechanically proven. The strongly
   typed System F core and the hydra-kernel test suite are steps toward that aim, and a mapping into Rocq
   is under active development as the intended foundation for actual correctness proofs. A direct
   corollary is that Hydra never continues past an error: a failed inference, a broken round-trip,
   or a mismatched cross-language result halts rather than degrading silently.

3. **No partial functions**: Hydra replaces partial functions with total ones. A function
   that cannot always produce a result declares that in its codomain: `hydra.core.lib.math.div`
   returns `optional<numeric>` rather than failing on division by zero, and safe primitives
   (e.g. `safeHead`) stand in for classically unsafe ones — no Hydra primitive is partial.
   Nothing fails out of band: recoverable failure is an ordinary value (`optional` or
   `either`), which makes error handling the caller's visible
   responsibility and failure behavior testable across implementations. The intended
   completion of this principle covers nontermination as well: a computation that would
   never yield a result should fail explicitly (for example, by exhausting a step budget)
   rather than hang — a direction under development alongside the Rocq mapping

4. **Strong typing everywhere**: System F polymorphism with Hindley-Milner inference
   ensures type safety while enabling generic programming

5. **All types are inferrable**: a type annotation is valid exactly when the annotated type
   could, in principle, have been inferred from an untyped term — annotations may make
   explicit what inference could discover, never assert what it could not. Polymorphism is
   therefore prenex only: universal quantifiers live at the level of type schemes (let-bound
   definitions and schema types), never nested under type constructors or inside field
   types. A `∀` inside a record field, a `list<∀a.a>`, and every similar configuration lie
   outside the inferrable fragment alike, and all fail the same way — unification rejects
   them at first use. This is what keeps Hindley-Milner inference complete and principal;
   polymorphic behavior is expressed through top-level polymorphic definitions instead
   (background on [issue #87](https://github.com/CategoricalData/hydra/issues/87))

6. **Bidirectionality**: Transformations (coders/adapters) work in both directions,
   enabling round-tripping

7. **Language parity**: The bootstrapping architecture ensures identical behavior
   across all full implementations (Haskell, Java, Python, Scala, TypeScript, Lisp)

8. **Hypergraph generalization**: N-ary records map naturally to hyperedges, avoiding artificial decomposition

9. **Primitives as bridges**: Built-in functions connect abstract computation to concrete execution

10. **Metadata and annotations**: Types and terms carry rich metadata for documentation,
    validation, and transformation hints

## Further reading

- [Graphs, logic, and lambda calculus](https://bit.ly/lg-kgc2024): KGC 2024 presentation on the LambdaGraph data model
- [[Testing]]: Hydra-kernel test suite architecture
- [[Property graphs]]: Property graph mappings and annotations
- [[Developers]]: Source code organization and development guide
- [Main README](https://github.com/CategoricalData/hydra): Project overview and use cases
- [Introductory blog post](https://gdotv.com/blog/introducing-hydra/):
  "Game changer? A first look at the Hydra project" (G.V, August 2025)
- [Bootstrapping demo](https://www.linkedin.com/posts/joshuashinavier_graph-programming-in-any-language-hydra-activity-7436798538312851456-kvN0):
  "Graph programming in any language" (7 min, March 2026)
- [Design document](https://bit.ly/hydra-design-doc): Original design rationale
