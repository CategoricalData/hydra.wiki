# Design lineage

Hydra began as a design document,
[Hydra: high-level design](https://docs.google.com/document/d/1vW3DGxBdEpAl0XTN6nizHzTq7ukcIgvUvIykPqoIQ60),
written in 2021 before any code existed. The document is public and unedited; its revision history
predates the first commit in this repository.

This page records how the implementation relates to that design — what changed, and what did not.
It is deliberately organized around the **divergences**, since those are what a reader cannot
reconstruct from the current documentation.

## What changed

| 2021 design | Today | Why |
|---|---|---|
| Simply typed lambda calculus, with parametric polymorphism and type classes listed as open questions | System F with Hindley-Milner inference and elaboration | Polymorphism proved foundational rather than an extension. See [[Inference]], [[Type classes\|Type-classes]] |
| Scala anticipated as the eventual source-of-truth language | Haskell, with the question reopened in [#672](https://github.com/CategoricalData/hydra/issues/672) (the kernel is now authored as textual `.hydra`, [#837](https://github.com/CategoricalData/hydra/issues/837)) | Bootstrapping inertia; the original reasoning (tooling, popularity) still stands |
| The `G(E)` / `G(D)` / σ / δ / τ graph formalism, worked out in detail | Absorbed into the unified data model; elements became bindings | The formalism did its job and then dissolved into the thing it described |
| "Hydrascript", a possible textual syntax — *"may or may not be necessary"* | Being built: [#497](https://github.com/CategoricalData/hydra/issues/497), [#710](https://github.com/CategoricalData/hydra/issues/710), [#711](https://github.com/CategoricalData/hydra/issues/711) | The document made it conditional on host-language authoring proving harder. That condition was met |
| Two initial implementations: Haskell and Scala | Nine hosts across six implementation families | See [[Language support|Language-support]] |

## What did not change

**Programs are graphs.** The document's first stated feature is *"a core data model (Hydra Core)
which is both a graph data model and a typed lambda calculus."* It works the idea out in full —
schema graphs whose data terms are another graph's schema terms, Hydra Core as its own schema graph —
and argues it through three unifications against its predecessors: types and values, labels and ids,
schema-level and data-level mappings.

What it does not do is name the idea or claim much for it. The justification offered is modest and
consistently practical: that these unifications *"will make Hydra's code base somewhat simpler."*
The name **LambdaGraph**, and the recognition that this was the central contribution rather than an
implementation convenience, came later. See [[Concepts]].

**Transformations as terms, not host code.** The document identifies its predecessor's central
limitation — transformations *"written in opaque, compiled code… not accessible for analysis,
optimization, or translation into other languages"* — and specifies that Hydra transformations be
Hydra terms instead. Every coder in the system is downstream of that decision.

**A minimal primitive surface.** *"It is important to keep these mandatory primitives to a minimum,
so as to reduce the burden of creating new Hydra language variants."* Ten hosts now exist, with C#,
Kotlin, and Swift proposed ([#679](https://github.com/CategoricalData/hydra/issues/679),
[#680](https://github.com/CategoricalData/hydra/issues/680),
[#681](https://github.com/CategoricalData/hydra/issues/681)). The constraint held, and is why adding
a host remains tractable.

## What exceeded the design

The document's third and final development stage was *"closing the loop"*: Hydra reading its own
source and generating implementations in additional languages. That is one-directional.

What exists is mutual: **every host generates every other host**, and the outputs are compared
byte-for-byte. The terms *mutual self-hosting* and *translingual programming* describe capabilities
the 2021 document did not anticipate and does not contain — they emerged as consequences of the data
model rather than as goals.

## Still open from 2021

Some ideas in the document remain unimplemented and are still live:

- **Constraints as a first-class, model-attached concept.** The document specified type constraints
  and structural constraints. Only the target-language half was built, as `LanguageConstraints`.
  Cardinality and path equations remain unrepresented.
- **"Stashing"** — reversible lossy transformation, where expressions unsupported by a target are
  preserved as annotations rather than discarded.
