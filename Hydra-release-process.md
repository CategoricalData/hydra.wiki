All official Hydra implementations are maintained in a single repository, and their releases are synchronized, so that compatibility of different Hydra artifacts can be understood on the basis of their version numbers alone, regardless of the implementation language.
However, this makes it very important to maintain a unified and consistent release process.

Releases are currently performed from the `main` branch, and involve the following basic steps:
1. Finalize any changes to the Hydra kernel (whose source of truth is the `Hydra/Sources/Kernel` directory in Hydra-Haskell).
1. Sync each implementation with the Hydra kernel SOT, and finalize any implementation-specific changes.
1. Run the common test suite, as well as implementation-specific tests, in each implementation directory. Check any language-specific metrics like code coverage.
1. Update generated code and documentation in each implementation directory. Upload documentation if applicable.
1. Publish implementation-specific code artifacts (see below).
1. Update `CHANGELOG.md`.
1. Tag the release from the finalized `main` branch (e.g. `git tag 0.42 -m '0.42 release' HEAD`, then `git push --tags`).

The following sections will cover implementation-specific release steps.

## Haskell releases

We have Haskell code in two top-level directories: `hydra-haskell` and `hydra-ext`. The following are Haskell-specific release steps:
* Set up your Haskell environment as described in the [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/README.md).
* Sync and finalize code changes as above.
* Check for the latest LTS version of Stack [on Stackage](https://www.stackage.org), then bump "resolver: lts-xx.yy" in [hydra-haskell/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/stack.yaml) and [hydra-ext/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/stack.yaml) to this version. The next build may take some time, as a new version of GHC is downloaded and installed.
* Update dependency versions (starting with 'base') in [hydra-haskell/package.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/package.yaml) and [hydra-ext/package.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/package.yaml) for compatibility with the new Stack LTS version, and also remove any no-longer-needed dependencies.
* Run the tests (`stack test` in both hydra-haskell and hydra-ext).
* Bump the version in both package.yaml files as appropriate.
* Initiate the release of hydra-haskell to Hackage (note that the Haskell code in hydra-ext is not currently published to Hackage):
  * Run `stack sdist`.
  * Click the Upload link on the [Hackage page](https://hackage.haskell.org/upload), selecting the *.tar.gz which was just built. You will initially see "Documentation|Unavailable" on the published page even though the version is immediately updated; it apparently takes some time for the build to complete. You will see "Build|InstalOk" and "Documentation|Available" once it is done.
  * Check the Hackage release [here](https://hackage.haskell.org/package/hydra) when it is ready.

## Java releases

We have Java code in two top-level directories: `hydra-java` and `hydra-ext`, with a master Gradle build in the root directory (see [build.gradle](https://github.com/CategoricalData/hydra/blob/main/build.gradle) and [settings.gradle](https://github.com/CategoricalData/hydra/blob/main/settings.gradle)). The following are Java-specific release steps:
* Set up your Java environment as described in the [Hydra-Java README](https://github.com/CategoricalData/hydra/blob/main/hydra-java/README.md).
* Sync and finalize code changes as above.
* Run all tests with `./gradlew test` in the root directory.
* Bump the version in the top-level `build.gradle` as appropriate.
* Update the JavaDocs.
  * Run `./bin/update-javadoc.sh` in the main branch, and commit the results.
  * Commit the result to [main](https://github.com/CategoricalData/hydra/tree/main), then pull into [docs](https://github.com/CategoricalData/hydra/tree/docs) and push.
  * Watch for notifications like "[hydra] build success on docs" in the #github channel of the [LambdaGraph Discord server](https://bit.ly/lg-discord).
  * Check the updated hydra-java JavaDocs [here](https://categoricaldata.net/hydra/hydra-java/javadoc) and the updated hydra-ext JavaDocs [here](https://categoricaldata.net/hydra/hydra-ext/javadoc/).
* Publish `hydra-java` and `hydra-ext` to Sonatype.
  * Add Sonatype credentials to the file `gradle.properties` in the root directory (do NOT check this file in), e.g. `sonatypeUserName=XXXyyyZZZ\nsonatypePassword=ABCDEF`.
  * Run `./gradlew :hydra-java:publishToSonatype`.
  * Run `./gradlew :hydra-ext:publishToSonatype`.
  * Log in to [Nexus](https://oss.sonatype.org/index.html).
  * Find the repository (under "Staging Repositories"), and "close".
  * Wait for completion of the previous step, then "release". Do *not* "drop" your repository.

It will take a short time (a couple of minutes) for staging, and a longer time  (as little as 15 minutes, or as much as nearly an hour) for promotion, before you can find the release through [search.maven.org](https://central.sonatype.com). Hydra releases are [here](https://central.sonatype.com/search?q=net.fortytwo.hydra). You will receive email notifications for completion of staging and promotion.

## Python releases

Hydra-Python uses modern Python tooling for building and releasing. The following are Python-specific release steps:

* Set up your Python environment as described in the [Hydra-Python README](https://github.com/CategoricalData/hydra/blob/main/hydra-python/README.md).
* Sync and finalize code changes as above.
* Run the comprehensive test suite:
  * Run `pytest` in the `hydra-python` directory for all tests (includes common test suite and Python-specific tests)
  * Run code quality checks: `ruff check` and `ruff format --check`
  * Run static type checking: `pyright`
* Update the `version` field in [pyproject.toml](https://github.com/CategoricalData/hydra/blob/main/hydra-python/pyproject.toml).
* Build distribution artifacts:
  * Use `python -m build` or `hatch build` to create wheel and source distribution
  * Verify artifacts are created in the `dist/` directory
* (Optional) Publish to PyPI:
  * Use `twine upload dist/hydra-{version}*` to publish the built artifacts
  * Requires PyPI credentials configured in `.pypirc` or via environment variables

