# Language support

Hydra targets many programming languages, supported to varying degrees. "Hydra can generate code in
language X" is a much weaker statement than "language X is a complete, self-hosting Hydra
implementation," and the gap between them has several distinct dimensions. This page describes those
dimensions and classifies each language, so a reader can tell how much weight a language can bear.

This is a **current-status page** — it records what each language *is today*; support evolves release to
release. It is a lens over the factual per-implementation status in the
[README Implementations table](https://github.com/CategoricalData/hydra/blob/main/README.md#implementations);
where they differ, the README is authoritative and this page should be updated to match. For what is
*published* where, see [[Releases]]; for release *policy*, [[Release-policy]].

## Two capabilities, one provenance

A Hydra implementation is described by **what it can do** (its capabilities) and **how it relates to
Hydra's own generation** (its provenance). These are independent — a linear "tier" would misrepresent
them — so this page classifies along both.

### The two capabilities

Hydra's pipeline has two halves that meet at typed terms (usually serialized as JSON — the interchange
form):

- **Generation** — *typed terms → target-language code.* Emitting native source from already-typed
  terms. This half runs no inference. It is what the two-level coder plus a host runtime provide, and
  what the hydra-kernel test suite verifies.
- **Authoring** — *source → typed terms.* Writing Hydra programs in a host-native DSL and running
  **inference** to produce fully-typed terms. This is the harder half: it requires an inference
  implementation efficient enough to type real programs at scale, which is gated by both the coder's
  sophistication and the host language's own power (and may be impractical for some languages). Note the
  *DSL surface itself is trivial to add*; the capability that matters is the inference behind it.

A language may have **generation only**, **authoring only** (rare), or **both** — in which case it is
**end-to-end**: a program can travel the whole pipeline within it.

### Provenance: target vs. self-hosting

Independently of capability, an implementation is characterized by *how it came to be*:

- **Target** — Hydra emits code *into* the language. Target-ness is about Hydra's coder, not about the
  language hosting anything; a target need not run Hydra at all.
- **Self-hosting** — the implementation is *generated from Hydra source* (the kernel written in Hydra)
  and can regenerate itself. This is a closure property, not a capability: a hand-written-from-the-spec
  implementation could be fully conformant yet not self-hosting. Per the
  [specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/index.md#3-conformance),
  self-hosting is *not* a conformance requirement.
- **Mutually self-hosting** — participates in the cross-implementation bootstrap: generated from Hydra
  via another host, and able to host the generation of others. Full bootstrap-matrix membership.

**Conformance** (below) and **publication** (shipping versioned release artifacts) are two further,
orthogonal flags noted per language.

## Classification of the current languages

Written as *[provenance] [capability] Hydra implementation*, e.g. "Java is a mutually-self-hosting,
end-to-end Hydra implementation."

### End-to-end, mutually self-hosting

Both capabilities, in the bootstrap matrix, fully conformant, published. The implementations to build on.

| Language | Capability | Self-hosting | Conformance | Published |
|----------|-----------|--------------|-------------|-----------|
| Haskell | end-to-end (reference authoring host; drives the build) | mutual | full | Hackage |
| Java | end-to-end (build host) | mutual | full | Maven Central |
| Python | end-to-end | mutual | full | PyPI + conda-forge |
| Scala | end-to-end (build host) | mutual | full | Maven Central (Scala 3) |

*Authoring for these four is verified — their coder DSLs are authored host-natively and are the source
of truth for generated output.*

### Self-hosting, generation-only

Generation-capable, self-hosting, fully conformant — but **authoring at scale is not yet established**
(whether their inference can type real untyped programs into JSON at acceptable cost is unverified). They
self-host as generation targets/hosts; adding an authoring DSL is trivial, but confirming
authoring-at-scale is the open question that would make them end-to-end.

| Language | Self-hosting | Conformance | Published | Notes |
|----------|--------------|-------------|-----------|-------|
| TypeScript | mutual (hosts all but Java — [stack-limit caveat](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-typescript/README.md)) | full | npm | all-pairs in progress (#409) |
| Clojure | mutual | full | not yet | shares the Lisp coder/runtime |
| Common Lisp | mutual | full | not yet | shares the Lisp coder/runtime |
| Scheme | mutual | full | not yet | shares the Lisp coder/runtime |
| Emacs Lisp | self-hosting (maturing) | full (as target) | not yet | shares the Lisp coder/runtime |

Full all-pairs bootstrapping across this set is tracked by
[#409](https://github.com/CategoricalData/hydra/issues/409).

### Targets (not yet hosts)

Hydra emits into these; they do not (yet) host either capability.

| Language | State |
|----------|-------|
| Go | Generation in progress — runtime scaffolding exists (`heads/go/`), coder works, not yet suite-green; on its way to a self-hosting generation implementation ([#289](https://github.com/CategoricalData/hydra/issues/289)). |
| Rust | Two-level coder in the `hydra-rust` package; no runtime. A target. |
| C++ | Two-level coder in `hydra-ext`; no runtime. A target. |
| Rocq | Generation-only target; no runtime. Were it given a runtime it would be a partial implementation, lacking `hydra.core.lib.effects` (the language has no I/O). |
| WebAssembly | Generation-only target; runtime in progress. |

## Conformance completeness: full vs. partial

Conformance means passing the **whole** hydra-kernel test suite — which **includes the effectful cases**
(`hydra.core.lib.effects`, `hydra.core.lib.files`, and other effect-dependent libraries).

- **Fully conformant** — passes the entire suite. Requires effect support (the host can perform I/O and
  other effects).
- **Partial** — passes only a subset, because it *lacks one or more libraries*. The canonical case is an
  **effect-less** host, which cannot perform effects and so is missing `hydra.core.lib.effects` (and any
  library that depends on it). A partial implementation is characterized by *what it lacks*, not
  described as "complete for a subset."

A host without I/O (e.g. Rocq, were it given a runtime) would be a **partial implementation lacking
`hydra.core.lib.effects`** — partial by the language's nature, not by immaturity. **No current host is
partial:** every implementation that hosts the suite today is effectful, so this status is defined for
completeness but has no present occupant (as with the "hand-written" provenance category).

## How a language advances

Typical path: two-level coder (a *target*) → add runtime + test runner → **fully conformant** (passes
the whole suite, effectful cases included; a host that cannot perform effects reaches only *partial*
conformance) → **self-hosting** (regenerates from Hydra source) → **mutually self-hosting** (all-pairs
bootstrap) → **published** artifacts → **authoring** (host-native DSL + inference at scale →
end-to-end). The authoring step is the frontier and is *orthogonal* — a self-hosting, published
implementation need not have it — and its hard part is inference at scale, not the DSL surface.

This page is descriptive of what each implementation *is*. Branding and 1.0 positioning are tracked
separately ([#495](https://github.com/CategoricalData/hydra/issues/495)); the technical requirements for
language support at 1.0 are tracked in their own issue.
