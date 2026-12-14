# Releases

This page indexes Hydra's published releases and package registries.
All Hydra packages in a release share a single version number.

For release policy, see [[Release-policy]]; for the publish procedure, see
[docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md).
For release notes, see
[CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md).

This page follows the same broad separation used by Apache TinkerPop's download page:
published package locations are listed separately from historical releases and release verification.
The release tooling now produces a signed, checksummed canonical source archive (see
[Release verification](#release-verification) below); Apache mirror/archive distribution remains future
work under [#441](https://github.com/CategoricalData/hydra/issues/441), as Hydra is not yet an Apache project.

## Published packages

Current package registries used by Hydra:

- **Hackage (Haskell)**: since 0.17 the Hydra Haskell packages publish per-package (the coder
  packages joined `hydra` / `hydra-haskell` / `hydra-kernel`,
  [#376](https://github.com/CategoricalData/hydra/issues/376)).
  The current publish set (all at the latest release) is:
  [`hydra`](https://hackage.haskell.org/package/hydra),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript).
  `hydra-ext` was published through 0.17.0, omitted from 0.17.1–0.17.3, and rejoined the publish set
  at 0.17.4.
- **Maven Central (Java)**:
  since 0.17 the Java artifacts publish under the `net.fortytwo.hydra.java` group, kept distinct from
  the Scala set's `net.fortytwo.hydra.scala` group so the two never collide on coordinates
  ([#519](https://github.com/CategoricalData/hydra/issues/519)):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript);
  0.16.x and earlier Java artifacts (and the historical `hydra` / `hydra-ext`) live under the original
  [`net.fortytwo.hydra`](https://central.sonatype.com/search?q=net.fortytwo.hydra) group
- **Maven Central (Scala)** (since 0.17):
  per-package Scala 3 artifacts (the `_3` suffix is sbt's Scala-version tag) under the
  `net.fortytwo.hydra.scala` group — kept distinct from the Java set's `net.fortytwo.hydra.java`
  group so the two never collide on coordinates ([#519](https://github.com/CategoricalData/hydra/issues/519)):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3);
  see [#491](https://github.com/CategoricalData/hydra/issues/491)
- **npm (TypeScript)** (since 0.17):
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript);
  see [#492](https://github.com/CategoricalData/hydra/issues/492)
- **PyPI (Python)**:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/),
  [`hydra-build`](https://pypi.org/project/hydra-build/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/),
  [`hydra-python`](https://pypi.org/project/hydra-python/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/)
- **conda-forge (Python)**:
  [`hydra-kernel`](https://prefix.dev/channels/conda-forge/packages/hydra-kernel),
  [`hydra-pg`](https://prefix.dev/channels/conda-forge/packages/hydra-pg),
  [`hydra-python`](https://prefix.dev/channels/conda-forge/packages/hydra-python),
  [`hydra-rdf`](https://prefix.dev/channels/conda-forge/packages/hydra-rdf)

The package set has changed over time.
Older releases were usually represented by the Hackage `hydra` package and, later, by Java artifacts.
Hydra 0.15 introduced per-package Java and Python distributions.
On Maven Central, `hydra-java` is available back to 0.2.0 and `hydra-ext` back to 0.7.0.

## Release verification

The canonical source release is a single source archive (`hydra-<version>-src.tar.gz`), accompanied by
a SHA-512 checksum (`.sha512`) and a detached GPG signature (`.asc`). The signature covers the
**uncompressed** `hydra-<version>-src.tar` (gzip is not byte-reproducible across git/gzip versions), so
verifying it means decompressing first. The public signing keys live in the repo-root
[KEYS](https://github.com/CategoricalData/hydra/blob/main/KEYS) file. To verify a download:

```bash
gpg --import KEYS
gunzip -k hydra-<version>-src.tar.gz                  # produces the uncompressed .tar
gpg --verify hydra-<version>-src.tar.asc hydra-<version>-src.tar
shasum -a 512 -c hydra-<version>-src.tar.gz.sha512   # or sha512sum -c on Linux
```

See [docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md)
("Verifying a release") for details, and
[docs/incubator-readiness.md](https://github.com/CategoricalData/hydra/blob/main/docs/incubator-readiness.md)
for how this measures up against Apache source-release expectations and what remains.

The signing tooling is in place and the release manager's signing key is registered in `KEYS`, so the
next release can ship a signed source archive. Apache mirror/archive distribution remains future #441
work.

## 0.18

### 0.18.2 "Shaggy" — 2026-12-14

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0182---2026-12-14).

Syntax release. The `.hydra` textual syntax gets its revised canonical form
([#857](https://github.com/CategoricalData/hydra/issues/857)): built-in type constructors apply by juxtaposition, sets and maps carry a `set`/`map` head,
`given`/`left`/`right` take plain arguments, primitive signatures are curried, and constraints move to a trailing
`where` clause.
Every kernel `.hydra` source is reprinted in the new form.
The parser still accepts the 0.18.1 forms, so most existing files keep working; the
[0.18.1 → 0.18.2 migration guide](https://claude.ai/artifact/65YxYRHtjmues853kfLcGf) walks through the exceptions.
Also lands a type-aware second pass for `.hydra` name resolution, omitted `none` fields in printed modules
([#877](https://github.com/CategoricalData/hydra/issues/877)), operator and destructuring sugar, declaration-order comparison of union values
([#848](https://github.com/CategoricalData/hydra/issues/848)), a VS Code grammar with a bundled language server, and the Coq-to-Rocq rename
([#871](https://github.com/CategoricalData/hydra/issues/871)).

**Breaking changes:**

- Six newly reserved words in `.hydra` code: `case`, `class`, `instance`, `kind`, `where` and `with`.
- A leading `∀` in a type definition now builds `Type.forall`, and a leading `forall` in a term signature now opens
  the type parameters.
- A trailing `@{…}` in a term or primitive signature annotates the parameter or result, not its type.
- In a `##` doc block, all prose before the first `@key` line is the description; comments come only from
  `## @comment` lines ([#878](https://github.com/CategoricalData/hydra/issues/878)).
- A dotted name whose prefix is the last segment of a bare import, such as `math.cos` after
  `import hydra.core.lib.math`, is a parse error ([#884](https://github.com/CategoricalData/hydra/issues/884)).
- The canonical printed form has changed, and printed modules start with `# hydra-syntax: 2`.
  A reprinted file needs a 0.18.2 parser.
- `hydra.core.typing.Parameter.name` is optional, and `Parameter` and `Result` gain an `annotations` field.
- `hydra-coq` is now `hydra-rocq` (`hydra.coq.*` → `hydra.rocq.*`, `generate-coq` → `generate-rocq`).
- `hydra.build.packagingProfile` is now `hydra.build.packaging`, and `hydra.build.manifestWriter` is now
  `hydra.build.manifests` ([#631](https://github.com/CategoricalData/hydra/issues/631)).
- Union values compare by the declared order of their variants, so sets and maps of union values can iterate in a
  different order.
- Function- and effect-bearing types are rejected as map keys, set elements, and equality or ordering operands.
- The `hydra.pg.subtermGraph` property-graph encoding has changed ([#864](https://github.com/CategoricalData/hydra/issues/864)).

Tag [`0.18.2`](https://github.com/CategoricalData/hydra/tree/0.18.2). Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.18.2),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.18.2),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.18.2),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.18.2),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.18.2),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.18.2),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.18.2),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.18.2),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.18.2),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.18.2),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.18.2),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.18.2),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.18.2)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.18.2),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.18.2),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.18.2),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.18.2),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.18.2),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.18.2),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.18.2),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.18.2),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.18.2),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.18.2),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.18.2)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.18.2),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.18.2),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.18.2),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.18.2),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.18.2),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.18.2),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.18.2),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.18.2),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.18.2),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.18.2),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.18.2)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.18.2/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.18.2/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.18.2/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.18.2/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.18.2/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.18.2/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.18.2),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.18.2),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.18.2),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.18.2),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.18.2)

46 packages across five registries; the four conda-forge packages follow from PyPI through the feedstock and will be
added here when they land. As in 0.17.4 through 0.18.1, `hydra-ext` is published to Hackage and PyPI but not to the
Maven Central channels ([#643](https://github.com/CategoricalData/hydra/issues/643)).
The source archive `hydra-0.18.2-src.tar.gz` is signed with the release key in `KEYS`.


### 0.18.1 — 2026-11-20

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0181---2026-11-20).

Textual-sources release. The whole `hydra-kernel`, including the primitive library `hydra.core.lib.*` and the test
modules, is now authored as textual `.hydra` files
([#837](https://github.com/CategoricalData/hydra/issues/837)), with the Haskell DSL modules kept as a byte-identical twin.
Primitives are declared with named parameters and `@param`/`@return` documentation.
Also lands `parseModules` for reading `.hydra` text into modules, the kernel JSON bundled into the published
`hydra-kernel` jar ([#786](https://github.com/CategoricalData/hydra/issues/786)), tail-call optimization for the Scala
and TypeScript coders ([#709](https://github.com/CategoricalData/hydra/issues/709)), named provisions
([#725](https://github.com/CategoricalData/hydra/issues/725)), and the property-graph encoding of term graphs
([#738](https://github.com/CategoricalData/hydra/issues/738)).

**Breaking changes:**

- `hydra.core.regex.QuantifierRange` is renamed `Range`.
- `hydra.ext.azure.dtld.SchemaPrimitive` is renamed `PrimitiveSchema`, and `SchemaComplex` is renamed `ComplexSchema`.
- `hydra.rust.syntax.TypePath` is renamed `PathType`.
- A `primitive` definition in `.hydra` text uses the named-parameter signature syntax,
  `primitive ifElse ∀x.(p: boolean, t: lazy x, f: lazy x) : x`.
- The raw case-statement keyword in textual syntax is now `cases`, and `and`/`or` are lazy in their second operand.

Tag [`0.18.1`](https://github.com/CategoricalData/hydra/tree/0.18.1). Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.18.1),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.18.1),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.18.1),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.18.1),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.18.1),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.18.1),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.18.1),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.18.1),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.18.1),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.18.1),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.18.1),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.18.1),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.18.1)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.18.1),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.18.1),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.18.1),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.18.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.18.1),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.18.1),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.18.1),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.18.1),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.18.1),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.18.1),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.18.1)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.18.1),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.18.1),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.18.1),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.18.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.18.1),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.18.1),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.18.1),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.18.1),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.18.1),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.18.1),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.18.1)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.18.1/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.18.1/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.18.1/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.18.1/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.18.1/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.18.1/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.18.1),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.18.1),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.18.1),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.18.1),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.18.1)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.18.1),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.18.1),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.18.1),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.18.1)

50 packages across six registries, including the four downstream conda-forge packages. As in 0.17.4 through 0.18.0, `hydra-ext` is published to Hackage and PyPI but not to the
Maven Central channels ([#643](https://github.com/CategoricalData/hydra/issues/643)).
The source archive `hydra-0.18.1-src.tar.gz` is signed with the release key in `KEYS`.


### 0.18.0 — 2026-09-30

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0180---2026-09-29).

First release of the 0.18 line, and a **breaking** one: it exists mainly to ship the module-name grammar
systematization ([#729](https://github.com/CategoricalData/hydra/issues/729)) as one coordinated
batch. Every module moves onto a uniform package-derived prefix. Kernel modules become `hydra.core.*`,
with the data model itself at `hydra.core.model`. Package modules become `hydra.<pkg>.*`, for example
`hydra.pg.*`, `hydra.rdf.*`, `hydra.ext.*`, `hydra.build.*`. Host-native overlay code moves to
`hydra.core.overlay.<lang>` or `hydra.<pkg>.overlay.<lang>`. Code that imports Hydra modules by name
needs updating.

The kernel **package** is still published as `hydra-kernel`. #729 also called for renaming it to
`hydra-core`, but that name is taken on PyPI and npm. The decision is tracked in
[#770](https://github.com/CategoricalData/hydra/issues/770).

Also in this release:

- **Translingual regex primitives** ([#603](https://github.com/CategoricalData/hydra/issues/603)):
  every `hydra.core.lib.regex` pattern now runs through the shared parse/print pipeline, so a pattern
  means the same thing on every host.
- **Silent-corruption fixes in the coder layer**
  ([#744](https://github.com/CategoricalData/hydra/issues/744),
  [#765](https://github.com/CategoricalData/hydra/issues/765),
  [#649](https://github.com/CategoricalData/hydra/issues/649)).
- **Self-generated specification pages** ([#723](https://github.com/CategoricalData/hydra/issues/723)).
- **Rust coder in its own package:** it moved out of `hydra-ext` into a new `hydra-rust` package
  ([#382](https://github.com/CategoricalData/hydra/issues/382)).
- **Registry-derived publish sets** ([#573](https://github.com/CategoricalData/hydra/issues/573)).

Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.18.0),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.18.0),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.18.0),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.18.0),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.18.0),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.18.0),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.18.0),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.18.0),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.18.0),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.18.0),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.18.0),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.18.0),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.18.0)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.18.0),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.18.0),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.18.0),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.18.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.18.0),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.18.0),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.18.0),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.18.0),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.18.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.18.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.18.0)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.18.0),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.18.0),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.18.0),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.18.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.18.0),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.18.0),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.18.0),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.18.0),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.18.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.18.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.18.0)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.18.0/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.18.0/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.18.0/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.18.0/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.18.0/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.18.0/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.18.0),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.18.0),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.18.0),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.18.0),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.18.0)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.18.0),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.18.0),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.18.0),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.18.0)

50 packages across six registries, including the four downstream conda-forge packages. As in 0.17.4 through 0.17.7, `hydra-ext` is published to Hackage and
PyPI but not to the Maven Central channels, where it does not yet compile for Java
([#643](https://github.com/CategoricalData/hydra/issues/643)). The new `hydra-rust` package is not
published in this release.

Both the source archive and **all** Maven Central artifacts (Java and Scala) are signed with the release
key in `KEYS` (`AAB83F3B1F4E67754A50D506FC93F19114D72013`). This fixes the 0.17.7 regression, where the
Maven artifacts carried the maintainer's older default key. The signature on the published `hydra-kernel`
POM was checked on Maven Central for both groups.

## 0.17

### 0.17.7 — 2026-09-15

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0177---2026-09-14).

Correctness-hardening point release, and the **final release on the 0.17.x line**. It closes a family
of silent cross-host correctness bugs in the equality, ordering, integer-narrowing, decimal and string
primitives, and adds the systematic test coverage that exposed them. No kernel-surface breaking
changes.

The theme is hosts silently disagreeing with one another while every test passed. New shared
cross-host fixtures uncovered roughly a dozen primitives that returned wrong results on one or more
non-Haskell hosts — `equal`/`compare` on collections, float equality, `bigintToIntN` narrowing,
`parseUint*` bounds, and astral-plane string operations
([#745](https://github.com/CategoricalData/hydra/issues/745),
[#742](https://github.com/CategoricalData/hydra/issues/742)). Alongside them, `Literal.decimal` gains
a real scale-preserving representation on every lossy-double host, and the generated
`Literal.Decimal` `equals`/`compareTo` on Java, Python and Scala stop ignoring scale
([#727](https://github.com/CategoricalData/hydra/issues/727),
[#719](https://github.com/CategoricalData/hydra/issues/719)); the `scaleDistinctTestNames` skip list
that had been masking the gap on five hosts is deleted.

Also fixed: the Java coder's recursive parametric union decoder now emits an explicit type
application instead of an untyped lambda
([#740](https://github.com/CategoricalData/hydra/issues/740)); Python's `hydra.lib.equality`/`ordering`
now satisfy IEEE `totalOrder` for `NaN` and signed zero
([#720](https://github.com/CategoricalData/hydra/issues/720)); the kernel JSON decoder rejects an
`Either` object carrying both `left` and `right` keys
([#743](https://github.com/CategoricalData/hydra/issues/743)); and two `kernelDefaultCoreProfile`
correctness defects are repaired ([#722](https://github.com/CategoricalData/hydra/issues/722)).

On the infrastructure side, module cache freshness becomes a Merkle hash over each module's dependency
closure ([#701](https://github.com/CategoricalData/hydra/issues/701)), `hydra.paths` is reshaped onto
the term-graph model ([#716](https://github.com/CategoricalData/hydra/issues/716)), the remaining
hand-coded host build logic is promoted into `hydra.build.*` with Java as the definitive second host
([#559](https://github.com/CategoricalData/hydra/issues/559)), and the shared `~/.stack` build slot
([#730](https://github.com/CategoricalData/hydra/issues/730)) was made portable to macOS — `flock(1)`
is util-linux and absent there, which had left `sync`, `test`, `bootstrap` and `prepare-release`
unrunnable on every Mac in the fleet.

Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.7),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.7),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.7),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.7),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.17.7),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.7),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.7),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.7),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.7),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.7),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.7),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.7),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.7)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.7),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.7),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.7),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.7),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.7),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.7),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.7),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.7),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.7),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.7),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.7)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.7),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.7),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.7),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.7),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.7),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.7),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.7),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.7),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.7),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.7),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.7)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.7/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.7/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.7/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.7/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.17.7/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.7/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.7),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.7),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.7),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.7),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.7)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.7),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.7),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.7),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.7)

50 packages across six registries, including the four downstream conda-forge packages. As at 0.17.4 through 0.17.6, `hydra-ext` is published to Hackage
and PyPI but excluded from the Maven Central channels, where it does not yet compile for Java
([#643](https://github.com/CategoricalData/hydra/issues/643)).

The canonical signed source archive carries the release key declared in the repository's `KEYS` file
(`AAB83F3B1F4E67754A50D506FC93F19114D72013`). The Maven Central artifacts, however, carry the
maintainer's older default key (`CB1A1E881899A1C4376E3A0397EB6C4FDF117D8A`) — the same key 0.17.5 and
earlier shipped, and a regression from 0.17.6. Both Maven publishers ignore the key selection they
document and fall back to gpg's default unless a key is pinned explicitly, and the pin was not set for
this run. The signatures are valid and the key is a published key of the maintainer; only the identity
differs from the one `KEYS` declares. Maven Central is immutable, so this cannot be corrected in place.
Both publish scripts now refuse to upload without an explicitly pinned signing key.

### 0.17.6 — 2026-08-31

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0176---2026-08-30).

Point release on the 0.17.x line, and the last backward-incompatible batch before the 1.0 surface
freeze. Five kernel-surface changes land together: `hydra.lib.{lists,sets,maps,strings}.null` becomes
`isEmpty` ([#682](https://github.com/CategoricalData/hydra/issues/682)); the `read*`/`show*` family
becomes `parse*`/`print*` ([#691](https://github.com/CategoricalData/hydra/issues/691));
`TypeScheme.constraints` changes from `optional<map>` to a plain `map`
([#683](https://github.com/CategoricalData/hydra/issues/683));
`TypeVariableConstraints.classes` changes from a list to a set
([#685](https://github.com/CategoricalData/hydra/issues/685)); and the constructor primitives are
finalized — `lists.pure` is removed, `optionals.given`, `eithers.left`/`right` and `pairs.pair` are
added ([#687](https://github.com/CategoricalData/hydra/issues/687)).

**This release is backward-incompatible.** Code written against 0.17.5 that uses any of the renamed or
removed names above must be updated.

Leading the non-breaking work: a genuine soundness gap in type inference is fixed — class constraints
now propagate through function-domain (contravariant) positions
([#702](https://github.com/CategoricalData/hydra/issues/702)), which had been papered over twice by
freezing `encodeMap`/`encodeSet` to monomorphic `Int`. The cold-seed path is rebuilt on the Java host
([#703](https://github.com/CategoricalData/hydra/issues/703)), removing a recurring class of red CI
that was structurally unavoidable for breaking core-type changes. `hydra.paths` is completed and
realigned with the term and type grammars, with the graph view moving to a new `hydra.shredding`
module ([#716](https://github.com/CategoricalData/hydra/issues/716)); `hydra.lib.ordering` becomes
genuinely structural on every host rather than falling back to comparing printed strings
([#718](https://github.com/CategoricalData/hydra/issues/718)); and hoisting no longer silently
produces terms with free variables ([#717](https://github.com/CategoricalData/hydra/issues/717)).

Release validation again surfaced defects the per-host CI jobs cannot catch. Four host-overlay
regressions were found by the cross-host bootstrap: Clojure narrowed `uint64` values through a signed
`long`, turning 2^64-1 into -1; Common Lisp's float printer overflowed to infinity on subnormals and
emitted a raw reader macro into generated Python, breaking the file; Clojure's float printer used a
lossy fixed-precision format; and Scheme's `snap-to-float32` erased the sign of negative zero. The
npm smoke test caught a circular import — `libraries` → `hydra.lexical` → `math` → `libraries` — that
made the packed TypeScript artifact throw on import, fixed by moving the shared integral helpers into
a leaf module ([#677](https://github.com/CategoricalData/hydra/issues/677)).

This is also the first Hydra release whose Maven Central artifacts are signed with the release key
declared in the repository's `KEYS` file. Neither sbt-pgp nor Gradle honoured the key selection they
document, and both silently fell back to the operator's default key; 0.17.5 and earlier carry that
default-key signature.

Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.6),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.6),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.6),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.6),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.17.6),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.6),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.6),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.6),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.6),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.6),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.6),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.6),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.6)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.6),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.6),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.6),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.6),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.6),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.6),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.6),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.6),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.6),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.6),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.6)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.6),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.6),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.6),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.6),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.6),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.6),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.6),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.6),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.6),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.6),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.6)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.6/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.6/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.6/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.6/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.17.6/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.6/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.6),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.6),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.6),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.6),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.6)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.6),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.6),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.6),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.6)

50 packages across six registries, including the four downstream conda-forge packages. As at 0.17.4 and 0.17.5,
`hydra-ext` is published to Hackage and
PyPI but not to Maven Central: it does not compile for the Java target
([#643](https://github.com/CategoricalData/hydra/issues/643)), and the Scala publish set has never
included it.

### 0.17.5 — 2026-08-20

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0175---2026-08-19).

Point release on the 0.17.x line, led by two language-surface changes. Sum-type eliminators unify on a
single scrutinee-first `match` convention ([#615](https://github.com/CategoricalData/hydra/issues/615)):
the `cases`/`match` helper pair is flipped across the Haskell, Java, Python and Scala DSLs, the
`optionals.cases` kernel primitive is renamed to `optionals.match`, and the corresponding
implementations are updated in TypeScript and all four Lisp dialects. The primitive set is also
tentatively finalized ([#417](https://github.com/CategoricalData/hydra/issues/417)): `strings.lines` and
`strings.unlines` are removed as primitives, their semantics preserved as `hydra.formatting.lines` /
`unlines` term helpers, with overlay implementations dropped across all ten hosts and callers repointed.

**This release is backward-incompatible.** Code written against 0.17.4 that uses `Optionals.cases` or
`strings.lines` / `strings.unlines` must be updated.

Alongside those, a symlink-aware filesystem family lands with native implementations for every host —
`status(followLinks)`, `createSymlink` and `readSymlink`
([#666](https://github.com/CategoricalData/hydra/issues/666)) — and Hydra's own build system continues
its migration into Hydra ([#416](https://github.com/CategoricalData/hydra/issues/416)) with
`hydra.build.walk` extension-glob helpers and `hydra.build.comparereportlogic`. Bug fixes include
`math.range` having been inclusive of both bounds
([#647](https://github.com/CategoricalData/hydra/issues/647)) and the promotion of `ShaclRdf` to a DSL
module so the SHACL pipeline works outside Haskell
([#652](https://github.com/CategoricalData/hydra/issues/652)).

As at 0.17.4, release validation surfaced defects that the per-host CI jobs cannot catch. The bootstrap
demo's static Haskell `package.yaml` was never given the `unix` dependency that `System.Posix.Files`
requires, which broke every `*-to-haskell` bootstrap cell
([#670](https://github.com/CategoricalData/hydra/issues/670)); and the bootstrap comparison silently
scored Scala and TypeScript target cells as passing while comparing zero files, because its target
switch was missing both languages ([#671](https://github.com/CategoricalData/hydra/issues/671)).

Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.5),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.5),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.5),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.5),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.17.5),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.5),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.5),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.5),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.5),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.5),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.5),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.5),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.5)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.5),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.5),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.5),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.5),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.5),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.5),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.5),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.5),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.5),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.5),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.5)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.5),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.5),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.5),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.5),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.5),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.5),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.5),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.5),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.5),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.5),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.5)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.5/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.5/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.5/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.5/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.17.5/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.5/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.5),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.5),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.5),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.5),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.5)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.5),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.5),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.5),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.5)

50 packages across six registries, including the four downstream conda-forge packages. As at 0.17.4, `hydra-ext`
is published to Hackage and PyPI but not
to Maven Central: it does not compile for the Java target
([#643](https://github.com/CategoricalData/hydra/issues/643)), and the Scala publish set has never
included it. It is expected to rejoin the Java set once that is fixed.

### 0.17.4 — 2026-08-09

[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0174---2026-08-09).

Point release on the 0.17.x line. Fixes an inference bug where a nominal type in the output-only
position of a primitive's signature was generalized to a free type variable instead of resolving as
nominal, which mis-typed generated Java and Python for `readFile`
([#637](https://github.com/CategoricalData/hydra/issues/637) and the associated
[#638](https://github.com/CategoricalData/hydra/issues/638) /
[#639](https://github.com/CategoricalData/hydra/issues/639) /
[#640](https://github.com/CategoricalData/hydra/issues/640) cluster). Also adds the `divide`
primitive ([#317](https://github.com/CategoricalData/hydra/issues/317)) and restores `hydra-ext` to
the publish set after its absence from 0.17.1–0.17.3.

Release validation surfaced several pre-existing cross-host generation defects that the per-host CI
jobs cannot catch, because only the bootstrap exercises one host generating another: overlay-lib
redirection was skipped for the Haskell target by the Java, Python and Lisp heads, so generated
Haskell imported `Hydra.Lib.*` instead of `Hydra.Overlay.Haskell.Lib.*`
([#630](https://github.com/CategoricalData/hydra/issues/630)).

Published packages (published incrementally; this list grows as each registry's upload lands):

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.4),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.4),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.4),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.4),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.17.4),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.4),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.4),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.4),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.4),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.4),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.4),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.4),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.4)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.4),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.4),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.4),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.4),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.4),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.4),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.4),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.4),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.4),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.4),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.4)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.4),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.4),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.4),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.4),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.4),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.4),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.4),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.4),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.4),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.4),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.4)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.4/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.4/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.4/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.4/),
  [`hydra-ext`](https://pypi.org/project/hydra-ext/0.17.4/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.4/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.4),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.4),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.4),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.4),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.4)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.4),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.4),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.4),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.4)

50 packages across six registries, including the four downstream conda-forge packages.
`hydra-ext` is published to Hackage and PyPI at 0.17.4 but not to Maven Central: it does not compile
for the Java target ([#643](https://github.com/CategoricalData/hydra/issues/643)), and the Scala
publish set has never included it. It is expected to rejoin the Java set once that is fixed.

### 0.17.3 — 2026-08-01

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.17.3).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0173---2026-08-01).

Point release on the 0.17.x line, focused on release-artifact integrity. Adds an artifact-level
publish-completeness gate ([#621](https://github.com/CategoricalData/hydra/issues/621)): every publish
path now inspects the *packaged* artifact (the `.tar.gz` / `.jar` / `.whl` / `.tgz` that would be
uploaded) and hard-fails if any module a package's manifest declares is missing — across all five
registries (Hackage sdists, Maven-Java jars, Maven-Scala jars, PyPI wheels, npm tarballs). This closes
the class of defect behind the 0.17.2 hydra-build truncation, where a stale local `dist/` shipped an
incomplete artifact that every prior check (which validated only the generated tree, never the packaged
archive) let through. The gate also caught and fixed a pre-existing PyPI packaging bug where `hydra-pg`
wheels dropped their non-`hydra.*` roots (`com.gdblab.*`, `openGql.*`).

Published packages (published incrementally; this list grows as each registry's upload lands):

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.3),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.3),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.3),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.3),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.3),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.3),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.3),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.3),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.3),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.3),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.3),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.3)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.3/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.3/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.3/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.3/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.3/)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.3),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.3),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.3),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.3),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.3),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.3),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.3),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.3),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.3),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.3),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.3)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.3),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.3),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.3),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.3),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.3),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.3),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.3),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.3),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.3),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.3),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.3)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.3),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.3),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.3),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.3),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.3)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.3),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.3),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.3),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.3)

48 packages across six registries, including the four downstream conda-forge packages.

### 0.17.2 — 2026-07-30

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.17.2).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0172---2026-07-28).

Point release on the 0.17.x line: promotion of the generator's routing and manifest logic into Hydra
(`hydra.build.*`, [#560](https://github.com/CategoricalData/hydra/issues/560)), per-package API-doc
publishing across Java/Scala/Python
([#616](https://github.com/CategoricalData/hydra/issues/616),
[#619](https://github.com/CategoricalData/hydra/issues/619),
[#620](https://github.com/CategoricalData/hydra/issues/620)), constraint-polymorphic arithmetic
(a `numeric` type class, [#566](https://github.com/CategoricalData/hydra/issues/566)), and new
effectful stream/file primitives. Also includes the base64 rename of the binary literal conversions
(`literals.binaryToString`/`stringToBinary` → `binaryToBase64`/`base64ToBinary`, a step toward
[#417](https://github.com/CategoricalData/hydra/issues/417)).

Published packages (published incrementally; this list grows as each registry's upload lands):

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.2),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.2),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.2),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.2),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.2),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.2),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.2),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.2),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.2),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.2),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.2),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.2)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.2),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.2),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.2),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.2),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.2),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.2),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.2),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.2),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.2),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.2),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.2)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.2),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.2),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.2),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.2),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.2),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.2),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.2),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.2),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.2),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.2),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.2)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.2/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.2/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.2/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.2/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.2/)
- npm:
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.2),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.2),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.2),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.2),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.2)
- conda-forge (downstream of PyPI, via the hydra-python-feedstock):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.2),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.2),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.2),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.2)

48 packages across six registries, including the four downstream conda-forge packages.

### 0.17.1 — 2026-07-16

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.17.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0171---2026-07-12).

Maintenance release on top of 0.17.0: package-validation framework (undeclared-dependency and
field/type-name checks), host→Python bootstrap fixes across Scala and the Lisp dialects, and
packaging cleanups. `hydra-build` — the build/packaging model promoted into Hydra — joins the
published set as a first-class package.

Published packages (published incrementally; this list grows as each registry's upload lands):

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.1),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.1),
  [`hydra-build`](https://hackage.haskell.org/package/hydra-build-0.17.1),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.1),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.1),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.1),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.1),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.1),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.1),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.1),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.1),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.1)
- Maven Central (Scala, group `net.fortytwo.hydra.scala`, Scala 3 `_3` artifacts):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.1),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-build_3/0.17.1),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.1),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.1),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.1),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.1),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.1),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.1),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.1),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-pg_3/0.17.1)
- Maven Central (Java, group `net.fortytwo.hydra.java`):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.1),
  [`hydra-build`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-build/0.17.1),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.1),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.1),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.1),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.1),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.1),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.1),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.1),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.1)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.1/),
  [`hydra-build`](https://pypi.org/project/hydra-build/0.17.1/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.1/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.1/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.1/)
- conda-forge:
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.1),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.1),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.1),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.1)
- npm (TypeScript):
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.1),
  [`hydra-build`](https://www.npmjs.com/package/hydra-build/v/0.17.1),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.1),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.1),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.1)

48 packages across six registries, including the four downstream conda-forge packages.

### 0.17.0 — 2026-07-01

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.17.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0170---2026-07-01).

First-class effects and I/O in the kernel, TypeScript and Scala reaching publishable parity with the
other hosts, and continued maturation of the published-host build model. This release also bifurcates
the JVM Maven artifact groups so Java and Scala publish sets never collide on coordinates
([#519](https://github.com/CategoricalData/hydra/issues/519)).

Published packages:

- Hackage (all Hydra Haskell packages now publish per-package; the coder packages were published
  at 0.17.0 on 2026-07-03, [#376](https://github.com/CategoricalData/hydra/issues/376)):
  [`hydra`](https://hackage.haskell.org/package/hydra-0.17.0),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.17.0),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.17.0),
  [`hydra-bench`](https://hackage.haskell.org/package/hydra-bench-0.17.0),
  [`hydra-coq`](https://hackage.haskell.org/package/hydra-coq-0.17.0),
  [`hydra-ext`](https://hackage.haskell.org/package/hydra-ext-0.17.0),
  [`hydra-go`](https://hackage.haskell.org/package/hydra-go-0.17.0),
  [`hydra-java`](https://hackage.haskell.org/package/hydra-java-0.17.0),
  [`hydra-jvm`](https://hackage.haskell.org/package/hydra-jvm-0.17.0),
  [`hydra-lisp`](https://hackage.haskell.org/package/hydra-lisp-0.17.0),
  [`hydra-pg`](https://hackage.haskell.org/package/hydra-pg-0.17.0),
  [`hydra-python`](https://hackage.haskell.org/package/hydra-python-0.17.0),
  [`hydra-rdf`](https://hackage.haskell.org/package/hydra-rdf-0.17.0),
  [`hydra-scala`](https://hackage.haskell.org/package/hydra-scala-0.17.0),
  [`hydra-typescript`](https://hackage.haskell.org/package/hydra-typescript-0.17.0),
  [`hydra-wasm`](https://hackage.haskell.org/package/hydra-wasm-0.17.0)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.17.0/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.17.0/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.17.0/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.17.0/)
- conda-forge:
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.17.0),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.17.0),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.17.0),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.17.0)
- Maven Central (Java) — new `net.fortytwo.hydra.java` group ([#519](https://github.com/CategoricalData/hydra/issues/519)):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-kernel/0.17.0),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-haskell/0.17.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-java/0.17.0),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-jvm/0.17.0),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-lisp/0.17.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-pg/0.17.0),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-python/0.17.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-rdf/0.17.0),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-scala/0.17.0),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.java/hydra-typescript/0.17.0)
- Maven Central (Scala, first release):
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-kernel_3/0.17.0),
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-haskell_3/0.17.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-java_3/0.17.0),
  [`hydra-jvm`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-jvm_3/0.17.0),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-lisp_3/0.17.0),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-python_3/0.17.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-rdf_3/0.17.0),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-scala_3/0.17.0),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra.scala/hydra-typescript_3/0.17.0)
- npm (TypeScript, first release):
  [`hydra-kernel`](https://www.npmjs.com/package/hydra-kernel/v/0.17.0),
  [`hydra-pg`](https://www.npmjs.com/package/hydra-pg/v/0.17.0),
  [`hydra-rdf`](https://www.npmjs.com/package/hydra-rdf/v/0.17.0),
  [`hydra-typescript`](https://www.npmjs.com/package/hydra-typescript/v/0.17.0)

## 0.16

47 packages across six registries, including the four downstream conda-forge packages.

### 0.16.1 — 2026-06-16

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.16.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0161---2026-06-16).

Production hardening and bootstrapping release: builds Hydra
from previously published host packages, does a full 9 × 9
cross-implementation bootstrapping sweep, and fixes self-containment issues in
the Hackage, Maven Central, and PyPI packages those bootstraps rely on.

Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.16.1),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.16.1),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.16.1)
- Maven Central:
  [`hydra-haskell`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-haskell/0.16.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.16.1),
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-kernel/0.16.1),
  [`hydra-lisp`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-lisp/0.16.1),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-pg/0.16.1),
  [`hydra-python`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-python/0.16.1),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-rdf/0.16.1),
  [`hydra-scala`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-scala/0.16.1),
  [`hydra-typescript`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-typescript/0.16.1)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.16.1/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.16.1/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.16.1/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.16.1/)
- conda-forge (first conda-forge release):
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.16.1),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.16.1),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.16.1),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.16.1)

20 packages across four registries, including the four downstream conda-forge packages.

### 0.16.0 — 2026-06-09

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.16.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0160---2026-06-09).

Primitive-metadata reification (`PrimitiveDefinition` with host-independent specs for every
standard-library primitive), self-hosting coder DSLs with all eight hosts passing the common test
suite, finalized `hydra.packaging`, and a deep kernel-vocabulary cleanup (`maybe`→`optional`,
order-preserving JSON).

Published packages:

- Hackage:
  [`hydra`](https://hackage.haskell.org/package/hydra-0.16.0),
  [`hydra-haskell`](https://hackage.haskell.org/package/hydra-haskell-0.16.0),
  [`hydra-kernel`](https://hackage.haskell.org/package/hydra-kernel-0.16.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.16.0),
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-kernel/0.16.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-pg/0.16.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-rdf/0.16.0)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.16.0/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.16.0/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.16.0/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.16.0/)

11 packages across three registries.
conda-forge packaging began with 0.16.1; there are no conda-forge packages for 0.16.0.

## 0.15

### 0.15.0 — 2026-04-29

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.15.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0150---2026-04-29).

Structural cleanup release: the repository moved to the `packages/` / `heads/` / `dist/` layout,
Java and Python shifted to per-package published artifacts, and JSON kernel format v1 was formalized.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.15.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.15.0),
  [`hydra-kernel`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-kernel/0.15.0),
  [`hydra-pg`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-pg/0.15.0),
  [`hydra-rdf`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-rdf/0.15.0)
- PyPI:
  [`hydra-kernel`](https://pypi.org/project/hydra-kernel/0.15.0/),
  [`hydra-pg`](https://pypi.org/project/hydra-pg/0.15.0/),
  [`hydra-python`](https://pypi.org/project/hydra-python/0.15.0/),
  [`hydra-rdf`](https://pypi.org/project/hydra-rdf/0.15.0/)
- conda-forge:
  [`hydra-kernel`](https://anaconda.org/conda-forge/hydra-kernel/files?version=0.15.0),
  [`hydra-pg`](https://anaconda.org/conda-forge/hydra-pg/files?version=0.15.0),
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.15.0),
  [`hydra-rdf`](https://anaconda.org/conda-forge/hydra-rdf/files?version=0.15.0)

## 0.14

13 packages across four registries, including the four downstream conda-forge packages.

### 0.14.1 — 2026-03-30

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.14.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0141---2026-03-30).

Patch release regenerating all implementations after a group-eval primitive fix.

Published packages:

- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.14.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.14.1)
- conda-forge:
  [`hydra-python`](https://anaconda.org/conda-forge/hydra-python/files?version=0.14.1)

### 0.14.0 — 2026-03-29

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.14.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0140---2026-03-29).

Major release adding Scala, Clojure, Common Lisp, and Scheme as complete implementations,
with Avro bidirectional coding and new demos.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.14.0)
- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.14.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.14.0)

## 0.13

### 0.13.0 — 2026-02-27

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.13.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0130---2026-02-27).

Major release completing Hydra-Python and Hydra-Java as self-hosting implementations
and demonstrating mutual self-hosting across Haskell, Java, and Python.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.13.0)
- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.13.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.13.0)

## 0.12

### 0.12.0 — 2025-08-28

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.12.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0120---2025-08-28).

Consolidation release with significant Python progress, kernel cleanup, and bookkeeping closures
for Java module ports.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.12.0)
- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.12.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.12.0)

## 0.11

### 0.11.0 — 2025-03-16

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.11.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0110---2025-03-16).

Type-inference rebase release aligning inference internals with Algorithm W.

Published packages:

- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.11.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.11.0)

## 0.10

### 0.10.0 — 2025-02-19

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.10.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#0100---2025-02-19).

Added initial Hydra-Python completion, GraphSON coding, provisional Hydra-Go, and dot-separated namespaces.

Published packages:

- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.10.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.10.0)

## 0.9

### 0.9.0 — 2025-01-06

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.9.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#090---2025-01-06).

Bootstrapped Hydra-Python and the JSON Schema coder; added a fluent Java DSL for flows.

Published packages:

- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.9.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.9.0)

## 0.8

### 0.8.1 — 2024-09-24

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.8.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#081---2024-09-24).

Patch release generalizing property-graph merging.

Published packages:

- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.8.1),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.8.1)

### 0.8.0 — 2024-09-09

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.8.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#080---2024-09-09).

Added C# support, Graphviz DOT coding, term accessors, and a Java error-handling change for Spark.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.8.0)
- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.8.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.8.0)

## 0.7

### 0.7.0 — 2024-08-21

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.7.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#070---2024-08-21).

Major module-organization release establishing DNS-style namespaces in `hydra-ext`
and promoting property-graph models into `hydra.pg`.

Published packages:

- Maven Central:
  [`hydra-ext`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-ext/0.7.0),
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.7.0)

## 0.6

### 0.6.0 — 2024-08-19

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.6.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#060---2024-08-19).

Type-system improvement release with System F type abstraction/application,
expanded language support, and revamped annotations.

Published packages:

- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.6.0)

## 0.5

### 0.5.3 — 2024-08-06

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.5.3).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#053---2024-08-06).

Patch release preserving map/set ordering during JSON serialization.

### 0.5.1 — 2024-08-01

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.5.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#051---2024-08-01).

Patch release with dependency updates and minor improvements after the 0.5.0 Hydra Core overhaul.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.5.1)

### 0.5.0 — 2024-07-26

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.5.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#050---2024-07-26).

Major Hydra Core overhaul replacing polymorphic core types with explicit type schemes
and revamping `Let` term encoding.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.5.0)
- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.5.0)

## 0.4

### 0.4.0 — 2024-07-10

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.4.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#040---2024-07-10).

Added null checks to generated Java, the Gremlin model, and Protobuf annotation refinements.

Published packages:

- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.4.0)

## 0.3

### 0.3.0 — 2024-06-05

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.3.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#030---2024-06-05).

Added an OpenCypher parser, KQL model and serializer, Delta Parquet model,
and early property-graph query support.

Published packages:

- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.3.0)

## 0.2

### 0.2.0 — 2024-01-10

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.2.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#020---2024-01-10).

Hydra-Java release with major Java tooling, Protobuf bidirectional coding,
property-graph validation, JSON support, and early OpenCypher support.

Published packages:

- Maven Central:
  [`hydra-java`](https://central.sonatype.com/artifact/net.fortytwo.hydra/hydra-java/0.2.0)

## 0.1

### 0.1.1 — 2022-12-04

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.1.1).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#011---2022-12-04).

Patch release with README polish.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.1.1)

### 0.1.0 — 2022-12-04

[GitHub tag](https://github.com/CategoricalData/hydra/releases/tag/0.1.0).
[CHANGELOG](https://github.com/CategoricalData/hydra/blob/main/CHANGELOG.md#010---2022-12-04).

First packaged Hydra release.
Included the core language, graph/module models, type inference, adapters, coders,
and early language support.

Published packages:

- Hackage: [`hydra`](https://hackage.haskell.org/package/hydra-0.1.0)
