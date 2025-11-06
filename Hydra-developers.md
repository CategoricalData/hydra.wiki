This page is for developers of Hydra itself. See [Contributors](https://github.com/CategoricalData/hydra/graphs/contributors).

**See also:**
- [Developer Recipes](https://github.com/CategoricalData/hydra/tree/main/docs/src/recipes) - Step-by-step guides for common development tasks, including creating new Hydra implementations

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

Primitive functions (built-ins) are implemented natively in each language:
* Haskell: [Hydra/Lib](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Lib)
* Java: [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/main/java/hydra/lib)
* Python: [hydra/lib](https://github.com/CategoricalData/hydra/tree/main/hydra-python/src/main/python/hydra/lib)

## Releases

### Hydra-Haskell release process

Find previous Hydra-Haskell releases [on Hackage](https://hackage.haskell.org/package/hydra).
You will need a Hackage account and appropriate permissions to publish new releases.
This is the process I usually follow:

* Pre-release readiness checks
  * Make sure the entire project has been brought up to date for the release. Check open issues, update documentation, etc. as needed.
  * Upgrade dependencies if this hasn't been done since the last release, taking care not to impact downstream consumers of Hydra
    * Bump "resolver: lts-xxx" in `hydra-haskell/stack.yaml` to the [latest LTS release](https://www.stackage.org) of Stack, then compile and run tests. Corresponding changes to dependencies in `hydra-haskell/package.yaml` may be required. Bump the version of the [base](https://hackage.haskell.org/package/base) dependency in package.yaml to the latest version supported by Stack. Also consider bumping the versions of the other dependencies in package.yaml, and remove any dependencies which are no longer needed. Compile and run tests.
    * Repeat the above step in `hydra-ext`. This is not necessary for the release, but it keeps the repository self-consistent.
  * Commit, review, and push to [main](https://github.com/CategoricalData/hydra/tree/main) any changes we made as part of the readiness checks above.
* Bump the version
  * Update the Hydra version in `hydra-haskell/package.yaml`. Also update the corresponding versions in the root `build.gradle` (for Hydra-Java) and in `hydra-ext/package.yaml`
  * Update [CHANGELOG.md](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/CHANGELOG.md), adding release notes.
  * Commit the change using a message like "Bumping Hydra version to 0.x.y".
* Release to Hackage
  * Create the Hackage release package (on main HEAD) with `cd hydra-haskell && stack sdist`
  * Upload the package [here](https://hackage.haskell.org/packages/upload), then periodically check on the status of the release.
* Tag the release
  * As soon as the release is confirmed to have succeeded, create a tag (e.g. `git tag 0.x.y -m '0.x.y release' [hash] && git push --tags` using the commit hash of main HEAD at the time of the release.

### Hydra-Java release process

In most cases, Hydra-Java releases should be coordinated with Hydra-Haskell releases, the exception being bug fix or minor feature releases which concern only Hydra-Haskell or only Hydra-Java. The following additional steps are required for Hydra-Java releases:

* Update JavaDocs
  * After bumping the release version (in hydra-haskell, hydra-ext, and the root build.gradle for Java), re-generate JavaDocs with `./bin/update-javadoc.sh` from the repository root. This generates JavaDocs to `docs/hydra-java/javadoc/` and `docs/hydra-ext/javadoc/`. Now add files, commit, and push to main as needed.
  * Check out the remote [docs](https://github.com/CategoricalData/hydra/tree/docs) branch of Hydra, then `git pull origin main` and `git push origin docs`. This will trigger the generation of the online JavaDocs. You should see notifications in the`#github` channel on the [LambdaGraph Discord server](https://bit.ly/lg-discord). The generated Hydra JavaDocs can be found [here](https://categoricaldata.github.io/hydra/hydra-java/javadoc).
* Release to Nexus
  * Once master HEAD is ready for the release, `cd hydra-java && ./gradlew publishToSonatype`. Then,
  * Log in to [oss.sonatype.org](https://oss.sonatype.org), assuming you have the credentials to publish Hydra-Java
  * Find the staging repository in the left sidebar under "Staging Repositories", then click to "close" it (do NOT "drop"). Supply a message like "Hydra-Java 0.x.y release".
  * Wait several minutes, then click "release" when that option is available. Again enter a message like "Hydra 0.x.y release".
  * It will take a variable amount of time for the release to propagate, sometimes up to an hour. When the release is available, you will see it [here](https://central.sonatype.com/search?q=net.fortytwo.hydra) as `net.fortytwo.hydra`.
* Tag the release
  * If you haven't already done so as part of the Hydra-Haskell release process (see above).