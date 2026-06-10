# Releases

This page indexes Hydra's published releases and package registries.
All Hydra packages in a release share a single version number.

For release policy, see [[Release-policy]]; for the publish procedure, see
[docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md).
For release notes, see
[CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md).

This page follows the same broad separation used by Apache TinkerPop's download page:
published package locations are listed separately from historical releases and release verification.
Hydra is not yet an Apache project, so source-release signing and Apache mirror verification are future work
under [#441](https://github.com/CategoricalData/hydra/issues/441).

## Published packages

Current package registries used by Hydra:

- **Hackage (Haskell)**:
  [`hydra`](https://hackage.haskell.org/package/hydra),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell)
- **Maven Central (Java)**:
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-kernel),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-pg),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-rdf);
  historical artifacts:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext),
  [`hydra`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra)
- **PyPI (Python)**:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/),
  [`hydra-python`](https://pypi.org/project/hydra-python/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/)
- **conda-forge (Python)**:
  [`hydra-kernel`](https://prefix.dev/channels/conda-forge/packages/hydra-kernel),
  [`hydra-python`](https://prefix.dev/channels/conda-forge/packages/hydra-python),
  [`hydra-pg`](https://prefix.dev/channels/conda-forge/packages/hydra-pg),
  [`hydra-rdf`](https://prefix.dev/channels/conda-forge/packages/hydra-rdf)

The package set has changed over time.
Older releases were usually represented by the Hackage `hydra` package and, later, by Java artifacts.
Hydra 0.15 introduced per-package Java and Python distributions.
On Maven Central, `hydra-java` is available back to 0.2.0 and `hydra-ext` back to 0.7.0.

## Release verification

Hydra release verification currently happens through the project release workflow.
See [docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md)
for the maintainer procedure.

Apache-style source-release signatures, checksums, and mirror/archive instructions are future #441 work.

## 0.16

**0.16.0 — 2026-06-09.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.16.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0160---2026-06-09).

Primitive-metadata reification (`PrimitiveDefinition` with host-independent specs for every
standard-library primitive), self-hosting coder DSLs with all eight hosts passing the common test
suite, finalized `hydra.packaging`, and a deep kernel-vocabulary cleanup (`maybe`→`optional`,
order-preserving JSON).

Published package links:

- Hackage: [`hydra-kernel-0.16.0`](https://hackage.haskell.org/package/hydra-kernel-0.16.0),
  [`hydra-haskell-0.16.0`](https://hackage.haskell.org/package/hydra-haskell-0.16.0),
  [`hydra-0.16.0`](https://hackage.haskell.org/package/hydra-0.16.0)
- Maven Central:
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-kernel/0.16.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-rdf/0.16.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-pg/0.16.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.16.0)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.16.0/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.16.0/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.16.0/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.16.0/)
- conda-forge: _publication in progress_

## 0.15

**0.15.0 — 2026-04-29.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.15.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0150---2026-04-29).

Structural cleanup release: the repository moved to the `packages/` / `heads/` / `dist/` layout,
Java and Python shifted to per-package published artifacts, and JSON kernel format v1 was formalized.

Published package links:

- Hackage: [`hydra-0.15.0`](https://hackage.haskell.org/package/hydra-0.15.0)
- Maven Central:
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-kernel/0.15.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.15.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-pg/0.15.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-rdf/0.15.0)
- PyPI: [`hydra-kernel`](https://pypi.org/project/hydra-kernel/),
  [`hydra-python`](https://pypi.org/project/hydra-python/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/)
- conda-forge: [`hydra-kernel`](https://prefix.dev/channels/conda-forge/packages/hydra-kernel),
  [`hydra-python`](https://prefix.dev/channels/conda-forge/packages/hydra-python),
  [`hydra-pg`](https://prefix.dev/channels/conda-forge/packages/hydra-pg),
  [`hydra-rdf`](https://prefix.dev/channels/conda-forge/packages/hydra-rdf)

## 0.14

**0.14.1 — 2026-03-30.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.14.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0141---2026-03-30).

Patch release regenerating all implementations after a group-eval primitive fix.

**0.14.0 — 2026-03-29.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.14.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0140---2026-03-29).

Major release adding Scala, Clojure, Common Lisp, and Scheme as complete implementations,
with Avro bidirectional coding and new demos.

Published package links:

- Hackage: [`hydra-0.14.1`](https://hackage.haskell.org/package/hydra-0.14.1),
  [`hydra-0.14.0`](https://hackage.haskell.org/package/hydra-0.14.0)
- Maven Central:
  0.14.1
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.14.1),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.14.1);
  0.14.0
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.14.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.14.0)

## 0.13

**0.13.0 — 2026-02-27.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.13.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0130---2026-02-27).

Major release completing Hydra-Python and Hydra-Java as self-hosting implementations
and demonstrating mutual self-hosting across Haskell, Java, and Python.

Published package links:

- Hackage: [`hydra-0.13.0`](https://hackage.haskell.org/package/hydra-0.13.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.13.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.13.0)

## 0.12

**0.12.0 — 2025-08-28.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.12.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0120---2025-08-28).

Consolidation release with significant Python progress, kernel cleanup, and bookkeeping closures
for Java module ports.

Published package links:

- Hackage: [`hydra-0.12.0`](https://hackage.haskell.org/package/hydra-0.12.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.12.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.12.0)

## 0.11

**0.11.0 — 2025-03-16.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.11.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0110---2025-03-16).

Type-inference rebase release aligning inference internals with Algorithm W.

Historical note:

- Documented in
  [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0110---2025-03-16).
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.11.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.11.0)

## 0.10

**0.10.0 — 2025-02-19.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.10.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0100---2025-02-19).

Added initial Hydra-Python completion, GraphSON coding, provisional Hydra-Go, and dot-separated namespaces.

Historical note:

- Documented in
  [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0100---2025-02-19).
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.10.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.10.0)

## 0.9

**0.9.0 — 2025-01-06.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.9.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#090---2025-01-06).

Bootstrapped Hydra-Python and the JSON Schema coder; added a fluent Java DSL for flows.

Historical note:

- Documented in
  [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#090---2025-01-06).
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.9.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.9.0)

## 0.8

**0.8.1 — 2024-09-24.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.8.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#081---2024-09-24).

Patch release generalizing property-graph merging.

**0.8.0 — 2024-09-09.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.8.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#080---2024-09-09).

Added C# support, Graphviz DOT coding, term accessors, and a Java error-handling change for Spark.

Published package links:

- Hackage: [`hydra-0.8.1`](https://hackage.haskell.org/package/hydra-0.8.1),
  [`hydra-0.8.0`](https://hackage.haskell.org/package/hydra-0.8.0)
- Maven Central:
  0.8.1
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.8.1),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.8.1);
  0.8.0
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.8.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.8.0)

## 0.7

**0.7.0 — 2024-08-21.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.7.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#070---2024-08-21).

Major module-organization release establishing DNS-style namespaces in `hydra-ext`
and promoting property-graph models into `hydra.pg`.

Published package links:

- Hackage: [`hydra-0.7.0`](https://hackage.haskell.org/package/hydra-0.7.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.7.0),
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.7.0)

## 0.6

**0.6.0 — 2024-08-19.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.6.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#060---2024-08-19).

Type-system improvement release with System F type abstraction/application,
expanded language support, and revamped annotations.

Published package links:

- Hackage: [`hydra-0.6.0`](https://hackage.haskell.org/package/hydra-0.6.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.6.0)

## 0.5

**0.5.3 — 2024-08-06.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.5.3).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#053---2024-08-06).

Patch release preserving map/set ordering during JSON serialization.

**0.5.1 — 2024-08-01.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.5.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#051---2024-08-01).

Patch release with dependency updates and minor improvements after the 0.5.0 Hydra Core overhaul.

**0.5.0 — 2024-07-26.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.5.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#050---2024-07-26).

Major Hydra Core overhaul replacing polymorphic core types with explicit type schemes
and revamping `Let` term encoding.

Historical note:

- Documented in
  [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#050---2024-07-26).
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.5.0)

## 0.4

**0.4.0 — 2024-07-10.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.4.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#040---2024-07-10).

Added null checks to generated Java, the Gremlin model, and Protobuf annotation refinements.

Historical note:

- Documented in
  [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#040---2024-07-10).
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.4.0)

## 0.3

**0.3.0 — 2024-06-05.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.3.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#030---2024-06-05).

Added an OpenCypher parser, KQL model and serializer, Delta Parquet model,
and early property-graph query support.

Historical note:

- Documented in
  [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#030---2024-06-05).
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.3.0)

## 0.2

**0.2.0 — 2024-01-10.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.2.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#020---2024-01-10).

Hydra-Java release with major Java tooling, Protobuf bidirectional coding,
property-graph validation, JSON support, and early OpenCypher support.

Published package links:

- Hackage: [`hydra-0.2.0`](https://hackage.haskell.org/package/hydra-0.2.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.2.0)

## 0.1

**0.1.1 — 2022-12-04.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.1.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#011---2022-12-04).

Patch release with README polish.

**0.1.0 — 2022-12-04.**
[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.1.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#010---2022-12-04).

First packaged Hydra release.
Included the core language, graph/module models, type inference, adapters, coders,
and early language support.

Published package links:

- Hackage: [`hydra-0.1.1`](https://hackage.haskell.org/package/hydra-0.1.1),
  [`hydra-0.1.0`](https://hackage.haskell.org/package/hydra-0.1.0)
