# Property graphs in Hydra

Hydra traces its origins to [Algebraic Property Graphs](https://arxiv.org/abs/1909.04881) (APG)
and the [Dragon](https://eng.uber.com/dragon-schema-integration-at-uber-scale) implementation of APG at Uber.
APG, like Hydra's formal model, is a hypergraph data model which generalizes property graphs
from loosely-typed vertices and binary edges to strongly-typed vertices and hyperedges
(i.e. edges which may have other projections apart from "out" and "in").
This helps bridge the gap between typical record-shaped enterprise data
(expressed in languages like SQL, Avro, or Protobuf) and graphs,
with a minimum of domain-specific mapping.

Hydra's property graph support includes:
- A core data model for typed property graphs (vertices, edges, properties, schemas)
- A mapping language for transforming record-shaped data into property graphs
- GraphSON serialization for TinkerPop-compatible graph databases
- A GQL (Graph Query Language) syntax model
- Graph validation against schemas
- Conversion from property graphs to RDF

## Core data model

The property graph data model is defined in
[Pg/Model.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Model.hs)
and code-generated into Haskell, Java, Python, Scala, TypeScript, and the Lisp dialects.
The key types are parameterized by the value types for ids and properties,
allowing the same model to be used with different concrete representations:

- **Vertex**: A labeled vertex with an id and a map of properties
- **Edge**: A labeled edge with an id, out-vertex id, in-vertex id, and properties
- **Element**: A union of vertex or edge
- **Graph**: A collection of vertices and edges, indexed by id
- **LazyGraph**: An alternative list-based representation for mapping scenarios
  where id uniqueness may not hold initially

The model also defines schema types for describing graph structure:

- **GraphSchema**: Vertex type and edge type definitions for a graph
- **VertexType** / **EdgeType**: Type-level descriptions of vertices and edges, including id type and property types
- **PropertyType**: A property's key, value type, and whether it is required

Additional types support adjacency-list views (`VertexWithAdjacentEdges`),
hierarchical dependency tracking (`ElementTree`, `ElementTypeTree`),
and edge direction (`Direction`: out, in, both, undirected).

## Mapping language

In order to support typical property graphs -- including those supported by
[Apache TinkerPop](https://tinkerpop.apache.org) -- n-ary records need to be mapped down
to binary edges.
Hydra provides an annotation-based mapping language, defined in
[Pg/Mapping.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Mapping.hs).
The main design considerations are:
- Mappings are expressed as annotations on source schemas
- Source elements are treated as property graph elements in the target

The mapping is implemented by the property graph coder in
[Pg/Coder.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Coder.hs).

### Annotation keys

Annotation keys are configurable; the default names are:

| Key | Purpose |
|-----|---------|
| `@label` | Vertex or edge label (distinguished by context) |
| `@id` | Value specification for vertex or edge id |
| `@key` | Property key for an annotated field |
| `@value` | Value specification for a property |
| `@outVertex` / `@inVertex` | Incident vertex specifications for edges |
| `@outEdge` / `@inEdge` | Incident edge specifications for vertices |
| `@outVertexLabel` / `@inVertexLabel` | Label for incident vertex when it cannot be inferred |
| `@outEdgeLabel` / `@inEdgeLabel` | Label for incident edge |
| `@ignore` | Skip a field rather than treating it as a property |

### Value patterns

Vertex and edge ids are given by patterns:
- `${}`: the value of the annotated field
- `${path/to/value}`: a path pattern, where the steps are field names
- `prefix[pattern]suffix`: a prefix or suffix appended to another pattern

For example, if a string-valued field `airportId` is annotated with `"@outVertex": "${}"`,
the entire value (e.g. `"KSJC"`) becomes the out-vertex id.
With `"@outVertex": "airport-${}"`, the id becomes `"airport-KSJC"`.

When a pattern includes a prefix or suffix, the result is always a string.
Otherwise, the `${}` pattern produces a native Hydra term according to the source schema.

### Vertices and edges

Any record type annotated with `@id` is a source type for a vertex or edge.
The coder looks for additional annotations (incident vertices or edges) to determine
whether records should be treated as vertices or edges.
`@label` may be omitted, in which case the label is taken from the source type name.

### Properties

By default, all fields not annotated with the keys above are treated as properties.
The property key is based on the field name unless `@key` is provided explicitly.
The `@value` annotation applies a value specification to a property value.
The `@ignore` annotation causes a field to be skipped.

### Schemas

A `Schema` is a helper object that configures the mapping with:
- Application-specific names for annotation keys
- Coders for vertex and edge ids
- Coders for property types and values

An example of mapping annotations in an Avro schema can be seen
[here](https://github.com/CategoricalData/hydra/blob/main/heads/haskell/src/test/avro-ext/aviationdemo/AirplaneInfo.avsc),
with corresponding JSON data
[here](https://github.com/CategoricalData/hydra/blob/main/heads/haskell/src/test/json-ext/aviationdemo/exampleAirplaneInfo.json).

## GraphSON

Hydra supports [GraphSON](https://github.com/apache/tinkerpop/blob/master/docs/src/dev/io/graphson.asciidoc),
Apache TinkerPop's JSON-based graph serialization format.
The syntax model in
[Pg/Graphson/Syntax.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Graphson/Syntax.hs)
is designed to be inclusive, supporting GraphSON 4.0 as well as earlier versions.

The model includes:
- **Vertex**: Id, label, in-edges, out-edges, and properties
- **AdjacentEdge**: Simplified edge representation for adjacency lists
- **Value**: A union of 23+ types including primitives (boolean, byte, short, integer, long, float, double, string),
  collections (list, set, map), and special types (bigDecimal, bigInteger, uuid, dateTime, duration, binary, null)
- **PrimitiveTypedValue** / **CompositeTypedValue**: Typed value representations using `@type` / `@value` fields

The GraphSON coder in
[Pg/Graphson/Coder.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Graphson/Coder.hs)
provides bidirectional encoding between GraphSON and JSON.

GraphSON output is compatible with TinkerPop-based graph databases including
Apache TinkerPop / Gremlin Server, JanusGraph, and Amazon Neptune.

## GQL

Hydra includes a syntax model for the ISO/IEC [GQL](https://en.wikipedia.org/wiki/Graph_Query_Language)
(Graph Query Language) standard, defined in
[Gql/OpenGql.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Gql/OpenGql.hs).
This is a comprehensive model based on the ANTLR grammar, covering:
- Data modification (INSERT, SET, REMOVE, DELETE)
- Pattern matching queries with filtering and projection
- Graph operations (CREATE/DROP SCHEMA, GRAPH, GRAPH TYPE)
- Composite queries (UNION, EXCEPT, INTERSECT)
- Expressions, operators, and function calls

This is currently a syntax model only; there is no GQL execution layer.

Hydra also defines a simpler, Hydra-native query model in
[Pg/Query.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Query.hs)
for pattern-matching queries over property graphs,
including vertex/edge patterns, projections, and binary/unary expressions.

## Validation

For the general validation framework this section relies on (the check/finding/verdict model,
`ValidationProfile`, and the full cross-package constraint catalog), see [[Validation]].

The validation module in
[Validate/Pg.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Validate/Pg.hs)
provides functions for validating property graphs against schemas.
Each validator takes a `ValidationProfile` (from `hydra.core.validation`) that
controls which checks are active and how findings are classified, and
returns a `ValidationResult` accumulating errors and warnings up to
caller-specified bounds:
- `validateGraph`: Validates an entire graph
- `validateVertex` / `validateEdge`: Validates individual elements
- `validateProperties`: Validates property types and values

`defaultPgProfile` ships in the same module as a sensible default
(every PG check classified as an error; `maxErrors = 1` for legacy
"first error wins" semantics).

## Conversion to RDF

Property graphs can be converted to RDF using the
[Pg/Rdf/Mappings](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Rdf/Mappings.hs)
tool:
- Vertices become RDF subjects with an `rdf:type` triple (from the vertex label)
- Vertex properties become property triples
- Edges become predicate triples (the edge label becomes the predicate)

Note that edge properties and edge ids are discarded in this conversion,
as standard RDF does not support properties on edges (RDF-star would be needed for this).

See [[RDF]] for more on Hydra's RDF support.

## Demos

### GenPG

The [GenPG demo](https://github.com/CategoricalData/hydra/tree/main/demos/genpg)
provides an end-to-end pipeline from CSV data to GraphSON property graphs.
It reads CSV files, decodes string values to typed terms,
applies mapping specifications, and outputs GraphSON (JSONL) suitable for graph database import.
The demo includes example datasets (sales, health) and supports an LLM-assisted workflow
for generating custom schemas.
See the [GenPG README](https://github.com/CategoricalData/hydra/blob/main/demos/genpg/README.md) for details.

### Avro to property graphs

The [Avro to property graphs demo](https://github.com/CategoricalData/hydra/tree/main/demos/avro)
transforms Avro-schema'd JSON data into either GraphSON property graphs or SHACL RDF,
demonstrating Hydra's ability to target multiple graph formats from the same source.

## Term graphs as property graphs

The `hydra.pg.subtermGraph` module encodes a term graph (the subterm structure of a Hydra term) as a property graph.
See the
[subterm graph specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/pg/subterm-graph.md)
and the [term graph specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/term-graph.md).

## Printing

The printing module in
[Pg/Printing.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Printing.hs)
provides human-readable formatting:
- Vertices: `id: (label: {key: value, ...})`
- Edges: `id: (out-id)-[:label {properties}]->(in-id)`

## Source files

| Component | Source |
|-----------|--------|
| Core data model | [Pg/Model.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Model.hs) |
| Mapping language | [Pg/Mapping.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Mapping.hs) |
| GraphSON syntax | [Pg/Graphson/Syntax.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Graphson/Syntax.hs) |
| GraphSON coder | [Pg/Graphson/Coder.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Graphson/Coder.hs) |
| Query model | [Pg/Query.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Query.hs) |
| Validation | [Validate/Pg.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Validate/Pg.hs) |
| GQL syntax | [Gql/OpenGql.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Gql/OpenGql.hs) |
| PG coder | [Pg/Coder.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Coder.hs) |
| PG to RDF | [Pg/Rdf/Mappings.hs](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/src/main/haskell/Hydra/Sources/Pg/Rdf/Mappings.hs) |

## See also

- [[Concepts]] - Core Hydra concepts including the LambdaGraph data model
- [[RDF]] - RDF, SHACL, and OWL support
- [Hydra-PG README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-pg/README.md) - Property graph package reference
- [APG paper](https://arxiv.org/abs/1909.04881) - Algebraic Property Graphs
- [TinkerPop integration slides](https://www.slideshare.net/joshsh/tinkerpop-2020) -
  Applying the APG approach to TinkerPop
