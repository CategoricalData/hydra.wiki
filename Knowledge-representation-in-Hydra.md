> Audience: readers who know OWL, RDFS, SHACL or description logic and want to see how Hydra relates to them,
> and readers who know Hydra and want to see where its formal foundations meet knowledge representation.
>
> This page is **informative**. The normative statement of Hydra's calculus is the
> [specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/index.md);
> where this page and the specification differ, the specification governs.
>
> Hydra's formalisms are being expanded in 0.18, so the story here is not finished.
> Every capability is marked **Today** (in the kernel), **In development** (an open issue, linked), or **Not claimed**.

Hydra's data model and type system overlap with ontology languages in several ways.
Hydra type graphs play the role of schemas and classes, Hydra data graphs play the role of instances, and there are increasing levels of support in the language for queries and inference rules. Hydra can generate SHACL shapes and RDF descriptions in a consistent way.
Hydra's formal foundations are different from those of OWL and description logic: they are type-theoretic rather than
model-theoretic, and they are shared with a programming language, so the same definitions that describe data also
describe the functions over it.
Hydra aims to bridge ontology-style modeling and validation and computation in one calculus, rather than layering
separate systems for each, while providing mappings for interoperability with external systems.
This page explains where the two worlds meet, what Hydra offers today, and where it is going.

## 1. The correspondence

Three traditions describe the same structures in different vocabularies.

| Logic | Lambda calculus | Graphs |
|---|---|---|
| proposition | type | a class of nodes, or a shape |
| proof | term | a node, with its structure |
| conjunction (A and B) | product: pair, record | a node with several outgoing edges |
| disjunction (A or B) | sum: either, union | a choice of one outgoing edge |
| implication (A implies B) | function type | a node whose value is computed |
| universal quantification (for all X) | polymorphism: `∀α. τ` | a pattern instantiated at many types |
| truth, absurdity | `unit`, `void` | one inhabitant, none |

This is the Curry–Howard correspondence: *types are propositions and terms are proofs*.
The calculus underneath is a **System F variant**: simply typed lambda calculus with parametric polymorphism and
Hindley–Milner inference, extended with named record, union and wrapper types.
The [Concepts](Concepts) page introduces the model and [Inference](Inference) explains how types are inferred.
The formal treatment is in the specification's
[data model](https://github.com/CategoricalData/hydra/blob/main/docs/specification/data-model.md) and
[type system](https://github.com/CategoricalData/hydra/blob/main/docs/specification/type-system.md) chapters.

The correspondence with graphs comes from the other direction: a Hydra graph's elements are terms, the references
between them are links, and a term can itself be read as a graph of its subterms
([term graphs](https://github.com/CategoricalData/hydra/blob/main/docs/specification/term-graph.md),
[Property graphs](Property-graphs)).

## 2. Coming from OWL: what you expect, and what Hydra offers

Many of the differences between Hydra and an ontology language have the same shape: you expect a feature, and Hydra
offers something else.
The table lists them systematically.
Rows marked *in development* link to the open issue.

| You expect (OWL, RDFS, SHACL) | Hydra instead | Status |
|---|---|---|
| **Class hierarchy** (`subClassOf`) | Composition and sum types, not inheritance: `type B = record{base: A, …}` extends A, and a closed union lists alternatives ([§3](#3-composition-instead-of-inheritance)) | Today |
| **Substitutability**: a B is usable wherever an A is | Explicit projection: `B/base` gives the A, and it composes as a term. A function's type shows exactly what it needs | Today |
| **Classification by properties** (defined classes, `equivalentClass`) | An instance of a record or union always names its type. Classification is an explicit step (a decoder, a function, validation) | Today |
| **One individual in several classes** | Several elements that reference one identity, each a role as its own record type, linked by keys or unification | Today |
| **Properties as global, first-class** (domain, range) | Fields are local to a record. A relationship can be its own record type, with any number of participants (a hypergraph), with no reification | Today |
| **Property characteristics** (symmetric, transitive, inverse, functional, keys) | Inference rules over graph fragments, and uniqueness constraints | In development ([#713](https://github.com/CategoricalData/hydra/issues/713), [#734](https://github.com/CategoricalData/hydra/issues/734)) |
| **Open world, unknown values** | A field's value is known. The set of relationship instances is not assumed complete. Unknowns in fragments are labeled nulls | Today (unification); queries in development ([#867](https://github.com/CategoricalData/hydra/issues/867)) |
| **No unique-name assumption, `owl:sameAs`** | No unique-name assumption. Unification merges compatible elements ([§4](#4-identity-and-unification)) | Today |
| **Cardinality and value restrictions** | A typed constraint vocabulary has landed (`hydra.core.constraints.model`). Enforcement is not yet in validation | In development ([#734](https://github.com/CategoricalData/hydra/issues/734), [#712](https://github.com/CategoricalData/hydra/issues/712)) |
| **Entailment: subsumption, classification, consistency** | Deductive, closed-world type inference and validation. Derivation of new facts by rules, with chase semantics | Types today; rules in development ([#713](https://github.com/CategoricalData/hydra/issues/713)) |
| **Generic definitions** ("a box of X", for every X) | Parametric polymorphism: defined once, checked by the type system. OWL and SHACL can describe each instance but not the generic definition | Today |
| **Validation** (SHACL) | A validation framework with profiles, and SHACL shape generation, with type parameters erased | Today |
| **Statements about statements** (named graphs, RDF-star, PROV-O) | Fragments, and modal and qualified assertions whose modalities are declared in the schema ([§6](#6-partial-and-qualified-knowledge-fragments-and-modalities)) | Representable today (`hydra.core.modal`); fuller support in development ([#713](https://github.com/CategoricalData/hydra/issues/713)) |
| **Querying** (SPARQL) | Query answering by unifying graph fragments against a graph | In development ([#867](https://github.com/CategoricalData/hydra/issues/867)) |
| **Interchange** (OWL, RDF, SHACL) | RDF and SHACL: types map to shapes and terms to RDF, with names mapped to IRIs. OWL: a useful mapping in both directions is being designed ([§8](#8-interoperability-with-owl-a-sketch)). Hydra already has an OWL syntax model | SHACL and RDF today (a normative encoding is being written, [#940](https://github.com/CategoricalData/hydra/issues/940)); OWL in design ([#946](https://github.com/CategoricalData/hydra/issues/946)) |
| **Computation** (outside the ontology language) | Functions are graph elements, and the same calculus defines data, constraints and transformations between data models | Today |

Hydra has a very different shape from OWL, and it maps more naturally into SHACL.
Not every Hydra schema can be captured in SHACL, and not every SHACL shape in Hydra, but the fit is better.

Two points about that last pair of rows deserve a sentence each.
First, checking is closed-world: a value that is not described by its type is an error, not a hint that there is more to
learn about the world.
Second, Hydra's mappings are designed to preserve conformance: if a value conforms to a type, the mapped value conforms
to the mapped type, under the target's own conformance relation. This is the design of the SHACL and RDF mapping and of
the property-graph mappings, and it is how a coder is checked
([Validation](Validation), [Property graphs](Property-graphs)).

## 3. Composition instead of inheritance

Hydra is based on algebraic data types, and it relies on composition rather than inheritance.
This is a fundamental difference with OWL, not a missing feature.

- **Extending a type.** `type B = record{base: A, others: …}` extends A without editing A. Nobody who owns A has to
  agree.
- **Using a B as an A.** Project it: `B/base` is an A. A function of type `A → C` applies to a B by composing with the
  projection. Nothing is coerced implicitly, so a function's type says exactly what it needs.
- **Alternatives.** A union lists its variants, and a `cases` over it must cover them or give a default. That
  exhaustiveness is what lets definitions be total (see [#907](https://github.com/CategoricalData/hydra/issues/907)).
  Open-ended hierarchies are the opposite trade.
- **An individual in several roles.** A Person who is also an Employee is not one element of two classes: it is a
  Person element and an Employee element that reference the same identity.
- **Relating existing types.** Two independently defined types are related by a function from one to the other, which
  is typed and explicit, not by a subclass declaration.

The costs, honestly:

- Data from untyped sources (RDF, JSON) needs an explicit classification step, a decoder that may be partial.
- Reclassifying an entity means creating a new element, not changing the type of an existing one.
- "Any A" needs a closed union listing the variants, and extending it means editing the union.

The benefits are that nothing is classified by accident, and that exhaustive matching and totality stay possible.

## 4. Identity and unification

Hydra does not make the unique-name assumption: two different names may denote the same thing.
Where OWL has `owl:sameAs`, Hydra's counterpart is **unification**.
Two records of the same type unify field by field; a labeled null unifies with anything; two different
literals do not unify.
So these merge:

```
arthur := Person{firstName = "Arthur", lastName = ?v1}
dent   := Person{firstName = ?v2,      lastName = "Dent"}
```

with `?v1 = "Dent"` and `?v2 = "Arthur"`, while

```
arthur := Person{firstName = "Arthur", lastName = "Miller"}
dent   := Person{firstName = ?v2,      lastName = "Dent"}
```

do not, because `"Miller"` and `"Dent"` differ.
Term unification over this fragment is in the kernel today.
Unification is also how type inference works.
In OWL, `sameAs` is asserted; here, an identification is derived, and a structural conflict, such as two different literals, shows that two elements are distinct.

## 5. Reasoning: today and in development

**Today.**
- *Type inference and checking* are deductive, closed-world and decidable
  ([Inference](Inference), [type system](https://github.com/CategoricalData/hydra/blob/main/docs/specification/type-system.md)).
- *Validation* checks that a value conforms to a schema ([Validation](Validation)).
- *Unification* of fragments with labeled nulls, as above.

**In development in 0.18.**
- *Inference rules* ([#713](https://github.com/CategoricalData/hydra/issues/713)). A rule is a pair of graph fragments
  that share labeled nulls: if the first fragment matches the graph, the second is added, with fresh nulls for what the
  rule introduces. A rule whose consequent is only equations merges elements, like a key.
Keys and uniqueness come first as a closed-world check (the reserved `uniqueness` constraint of
[#734](https://github.com/CategoricalData/hydra/issues/734)), and possibly later as an inference rule. The semantics of a store under
  its rules is given by the **chase**, the standard procedure for dependencies with labeled nulls in data exchange, so
  that certain answers to positive queries come from one canonical result. This is chase semantics, not OWL-style
  model theory, and the termination of the chase will need explicit conditions, in the spirit of the
  [totality rule](https://github.com/CategoricalData/hydra/blob/main/docs/specification/reduction.md#81-termination).
- *Query answering* over fragments ([#867](https://github.com/CategoricalData/hydra/issues/867)): an answer is a
  substitution for the fragment's nulls under which every binding matches the graph. An empty answer is not a negation.
- *Modal and qualified assertions* and *fragments*: see [§6](#6-partial-and-qualified-knowledge-fragments-and-modalities).
- *Value constraints* ([#734](https://github.com/CategoricalData/hydra/issues/734),
  [#712](https://github.com/CategoricalData/hydra/issues/712)): the vocabulary has landed, and enforcement is next.
  Constraints that range over a whole graph, such as uniqueness, apply to the graph read as the `let` term it is.

**Not claimed.** Hydra does not do DL-style subsumption or classification over a class hierarchy, and it has no
class hierarchy.

## 6. Partial and qualified knowledge: fragments and modalities

Knowledge rarely arrives complete, unqualified and from one source. "Alice told us Ford's name but not where he was
born." "Arthur must not…" "As of 1946…" "In California…" Hydra's representation has two ingredients for this: graph
fragments, which hold partial knowledge, and modalities, which qualify it.

**Fragments.** A fragment is a graph with holes: a list of bindings, plus a set of *labeled nulls*, which are typed
unknowns standing for values or identities that are not known.

```
ford := Person{name = "Ford Prefect", birthPlace = ?b}
```

Here `?b` is a null: Ford has a birthplace, and what it is is not known. The same shape serves three purposes.
As *data*, it records what is known. As a *query*, it is matched against a graph, and an answer is a substitution for
the nulls. As the two halves of a *rule*, nulls shared between the antecedent and the consequent link what is matched to
what is added. In the Semantic Web these are three different things: a graph with blank nodes, a SPARQL graph pattern,
and a rule body and head. Because unification merges compatible elements ([§4](#4-identity-and-unification)),
fragments about the same entity can be combined.

**Qualified statements.** A statement can be a fragment, a conjunction, a disjunction, an equation, or a *modal
envelope*: a statement qualified by a modality, as in "Alice says …", "Arthur must …", "during 1946 …", "in
California …". Envelopes nest to any finite depth. A modality is declared in the schema, like a record type:
- a name, such as `says`, `must` or `during`;
- optionally an index type, such as an agent, a time or a place;
- the frame conditions it satisfies (reflexive, transitive, and so on, so that knowledge, obligation and time can behave
  differently);
- optionally an accessibility relation, given by an ordinary record type: a `PartOf` relation lets a statement about a
  place hold for the places inside it.

An *assertion* pairs a statement with a stable name and annotations (evidence, basis, time of capture, confidence), so
that other assertions can refer to it: hearsay, warrant, retraction.

**Worlds.** Each qualified context is a world with its own fragments. All worlds share one schema, and only the data
varies. A rule can move a fragment from an inner world into an enclosing one; its nulls come along and are unified
with what the enclosing world already says. When two sources disagree about a null, the result is a *contested* null
that records both candidates, so disagreement is data, not an exception.

**Evaluating statements.** The intended use is to check a statement against a stored graph of worlds, not to search
for models, so the cost grows linearly with the stored data, and nesting is only recursion. Negation appears under a
modality ("Alice does not know …"), not in the ground data.

**Relation to existing practice.** Description logic is itself a modal logic (`ALC` is multimodal K, and `∃R.C` is a
diamond), but its modalities are spent on the roles between individuals. Statements qualified by source, time, agent
or place are, in RDF practice, annotations with no semantics of their own: named graphs, PROV-O, RDF-star, Wikidata
qualifiers. In Hydra the qualification is part of the schema, it has a defined reading, and it lives in the same
calculus as the data. The two dimensions are kept apart, so that evaluation stays tractable. This object-level
logic is also separate from the logic of Hydra's own type system ([§1](#1-the-correspondence)), where `effect` is a
modality of a different kind.

## 7. RDF and SHACL

SHACL is a **validation** language, with elements of an ontology language: shapes constrain a graph, and a graph
conforms or does not, while shapes can also target and constrain classes, using RDFS class membership and subclass
relations. This is the closest match to what Hydra does with its own types, and Hydra's record-structured data maps onto
it naturally. A Hydra type is, in this respect, a shape, and checking that a value inhabits a type is validation against
it.

The type-level mapping to SHACL and the term-level mapping to RDF are **consistent**: a term that conforms to a type
becomes an RDF description that validates against the shapes graph generated from that type. The mapping
([RDF](RDF) describes the coder; a specification is being written in
[#940](https://github.com/CategoricalData/hydra/issues/940), which also lists the exceptions) takes types to shapes and
terms to RDF.

| Hydra type | SHACL shape |
|---|---|
| Record | A node shape, with a property shape for each field |
| Union | `sh:xone`: exactly one of the variant shapes |
| Optional | A property shape with `sh:minCount 0` |
| Set | A property shape with no `sh:maxCount` |
| Literal type | `sh:datatype`, with an XSD datatype (`xsd:int` for `int32`, `xsd:string` for `string`, and so on) |

| Hydra term | RDF |
|---|---|
| Record | A description with an `rdf:type` triple and a triple for each field |
| Union | A description whose `rdf:type` names the variant |
| List | An RDF list (`rdf:first`, `rdf:rest`, `rdf:nil`) |
| Set | Several descriptions |
| Map | A description with a key IRI for each entry |
| Optional | The inner value, or nothing |
| Wrapper | The unwrapped value, with an `rdf:type` triple |

Names become IRIs by a URN scheme: the IRI of a type is `urn:` followed by its Hydra name, and the IRI of a field is
derived from the record's module and name and the field name. Blank nodes are generated for anonymous descriptions.
Literals carry XSD datatypes.

What does not map: function types have no SHACL counterpart, and polymorphism is erased. A type parameter becomes
"any value", and an application `F x` is encoded as `F`. SHACL has no direct equivalent of maps either. The
consistency runs in one direction: the shapes are open, and admit graphs that no Hydra term produces.

SHACL's closed constraints, cardinalities and datatypes correspond to record fields, optional types and literal types,
and its richer constraints correspond to the value constraints of [§5](#5-reasoning-today-and-in-development).
Hydra maps more naturally into SHACL than into OWL: not every Hydra schema can be captured in SHACL, and not every
SHACL shape in Hydra, but the fit is better.

## 8. Interoperability with OWL: a sketch

OWL is a family of description logics with a **model-theoretic semantics**: an ontology denotes the set of its models,
and reasoning is entailment over them (subsumption, satisfiability, classification).
Hydra's formality is **type-theoretic**: a term has a type if it can be derived by typing rules, and meaning is given by
[reduction](https://github.com/CategoricalData/hydra/blob/main/docs/specification/reduction.md).
These are different kinds of formality rather than stronger and weaker versions of one.
Where Hydra gains rules, their meaning is given by the chase.
Hydra is moving in the direction of the capabilities that ontology languages provide.

Interoperability with OWL is a goal. The aim is a *useful* mapping from Hydra to OWL and from OWL to Hydra, not an
interchange: the two are not interchangeable, and the incompatibilities will be documented construct by construct
alongside the mapping. This is a sketch; the design is tracked in [#946](https://github.com/CategoricalData/hydra/issues/946).

**Schema side, Hydra to OWL 2.**

| Hydra | OWL | Fit |
|---|---|---|
| Record type | A class | Good |
| Field with a literal type | A datatype property, with domain and a datatype range | Good |
| Field with a record or union type | An object property, with domain and range | Good |
| Required or optional field | An `exactly 1` or `max 1` restriction (a functional property) | Good |
| Closed union | `owl:disjointUnionOf`, which states both covering and disjointness | Good: exhaustiveness is expressible |
| Union of unit variants (an enum) | `ObjectOneOf` | Good |
| Set | A multi-valued property | Good |
| List | An unordered multi-valued property (loses order and duplicates), or an indexed structure | Lossy |
| Map | Reified entries with a key and a value | Awkward |
| Wrapper | A derived datatype, or a class with a `value` property | Loses nominal distinctness |
| Polymorphism | Erased, or specialized per instance (below) | Design choice |
| Function types | No counterpart | Erased, as in SHACL |

The constraint vocabulary ([#734](https://github.com/CategoricalData/hydra/issues/734)) maps well: cardinality to
cardinality restrictions, range, length and pattern to datatype facets, membership to `DataOneOf`, uniqueness to
`owl:hasKey`, and boolean combinations to class constructors.
Polymorphism can be handled by *specialization*: instantiating a polymorphic definition at each of its uses gives each
instance its own class (a `BoxOfString`), which is the only way OWL can describe each instance.
Rules ([#713](https://github.com/CategoricalData/hydra/issues/713)) map in part: transitive, symmetric and inverse
patterns become property characteristics, and equality-generating rules become keys or functional properties.
Rules that introduce new individuals lie outside OWL DL and stay in Hydra.

**Data side.** Elements become individuals, with names mapped to IRIs as in the RDF encoding. Labeled nulls become
anonymous individuals, and derived identifications become `owl:sameAs`. Whether the record classes are asserted
pairwise disjoint, so that an individual names exactly one type, is an option, because it costs reasoner time.

**What the mapping is meant to guarantee.** In OWL's own terms: a Hydra value that conforms to its type maps to data
that is *consistent* with the mapped schema. The converse does not hold, because OWL does not validate. Under its open-world
semantics a missing required field is not an inconsistency; the reasoner infers that a value exists.

**OWL to Hydra.** As *data*, an ontology is a value of the OWL syntax model that Hydra already has, so Hydra programs
can read, transform and analyze OWL. As a Hydra *schema*, only a fragment translates: classes with functional
properties, datatype ranges and disjoint unions, which is the part closest to SHACL. Class hierarchies, equivalences
and property chains have no schema counterpart in Hydra, and stay as data, possibly with rules.

**How the two fit together.** Hydra validates and computes; an OWL reasoner does the open-world classification that
OWL does well. Hydra can generate the schema and the data, a reasoner can run, and the inferred classifications can
come back as Hydra data.

## 9. Polymorphism

OWL and SHACL can describe each *instance* of "a box of X": there can be a class `BoxOfInteger` and a class
`BoxOfString`, and each can be given its shape.
What they cannot do is define "a box of X" *generically*, once, for every X, and relate the instances to one another.
In Hydra, `Box a` is one definition, and the instances share it by construction.

## Further reading

- [Concepts](Concepts), [Inference](Inference), [Validation](Validation), [Type classes](Type-classes)
- [RDF](RDF) and [Property graphs](Property-graphs) for the schema mappings
- The [specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/index.md), for the formal statement
