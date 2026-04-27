All official Hydra implementations are maintained in a single repository,
and their releases are synchronized,
so that compatibility of different Hydra artifacts can be understood
on the basis of their version numbers alone, regardless of the implementation language.
However, this makes it very important to maintain a unified and consistent release process.

As of March 2026, there are seven complete Hydra bootstrapping hosts -- Hydra-Haskell, Hydra-Java,
Hydra-Python, Hydra-Scala, Hydra-Clojure, Hydra-Common Lisp, and Hydra-Scheme -- which pass the
common test suite. Hydra-Emacs Lisp also passes the test suite but does not yet participate
in bootstrapping. The four Lisp dialects share a single coder and serializer.

## Release workflow

Releases are currently performed from the `main` branch and involve the following steps:

1. Finalize any changes to the Hydra kernel
   (whose source of truth is the `Hydra/Sources/Kernel` directory in Hydra-Haskell).
1. Bump the version number using `bin/bump-version.sh` (see "Version synchronization" below).
   This must happen before syncing
   so that the new version appears in all generated code, documentation, and packages.
1. Regenerate all implementations using `bin/sync-all.sh` (see "Synchronizing all implementations" below).
1. Run `./bin/verify-release.sh` from the repository root
   to confirm all implementations are consistent and passing
   (see "Pre-release verification" below).
1. Update `CHANGELOG.md` (see "Updating the changelog" below).
1. Commit all changes and tag the release
   (e.g. `git tag 0.13.0 -m '0.13.0 release' HEAD`, then `git push && git push --tags`).
1. Publish implementation-specific code artifacts (see the Haskell, Java, and Python sections below).

```bash
# Recommended release commands
bin/bump-version.sh 0.13.0        # Bump version everywhere
bin/sync-all.sh                    # Regenerate all implementations
bin/verify-release.sh              # Pre-release verification
# Update CHANGELOG.md, commit, tag, push, publish
```

## Version synchronization

All implementations share a single version number.
The canonical version lives in the `VERSION` file at the repository root,
and `bin/bump-version.sh` propagates it to all config files.

### Bumping the version

```bash
# Set the new version and propagate to all config files
bin/bump-version.sh 0.13.0

# Or, if you've already edited the VERSION file manually:
bin/bump-version.sh
```

The script validates the version format (X.Y.Z), writes it to the `VERSION` file
(if a version argument is given), and patches all of the following files:

| File | Format |
|------|--------|
| `VERSION` | `0.15.0` |
| `heads/haskell/package.yaml` | `version: 0.15.0` |
| `demos/bootstrapping/resources/haskell/package.yaml` | `version: 0.15.0` |
| `build.gradle` (root) | `version = '0.15.0'` |
| `demos/bootstrapping/resources/java/build.gradle` | `version = '0.15.0'` |
| `packages/hydra-scala/build.sbt` | `version := "0.15.0"` |
| `heads/python/pyproject.toml` | `version = "0.15.0"` |
| `demos/bootstrapping/resources/python/pyproject.toml` | `version = "0.15.0"` |

The `./bin/verify-release.sh` script checks that all version strings match.

## Synchronizing all implementations

The `bin/sync-all.sh` script regenerates every generated artifact in the Hydra repository.
This is a long-running operation that runs six phases in order, stopping at the first error.
Use `--quick` to skip tests during iterative development.

**Phase 1: DSL → JSON + Haskell kernel** (`heads/haskell/bin/sync-haskell.sh`)
1. Build the required Haskell executables (`update-json-main`, `update-json-test`,
   `update-json-manifest`, `verify-json-kernel`, `bootstrap-from-json`,
   `digest-check`, ...)
2. Export every kernel and test module to JSON under `dist/json/<pkg>/`
   (via `update-json-main` + `update-json-test`).
3. Verify the JSON kernel against the in-memory kernel and write the
   per-package JSON manifest.
4. Regenerate the Haskell kernel and test modules from JSON
   (`bootstrap-from-json --target haskell`).
5. Post-process generated files (today this is a no-op; see
   `docs/recipes/maintenance.md` "Known accepted patches").
6. Run `stack test` (skipped with `--no-tests`).

**Phase 2: Synchronize all target languages**
- From the worktree root, `./bin/sync-all.sh` regenerates every
  (package, target) combination and runs every target's tests.
- Internally this runs `bin/sync-packages.sh`, which performs:
  - **Phase 1** (DSL → JSON): `transform-haskell-dsl-to-json --all` in
    one Haskell universe load, routing per-package via
    `namespaceToPackage`.
  - **Phase 2** (assemble): per-(package, target) call into
    `heads/<lang>/bin/assemble-distribution.sh`, skipping any
    (pkg, target) combinations outside the package's declared
    `targetLanguages`.
  - **Phase 3** (tests): per-target invocation of
    `heads/<lang>/bin/test-distribution.sh`. Fails fast on the first
    failing target.
- Individual targets can be driven with `bin/sync.sh --hosts <H,...>
  --targets <T,...>` (matrix tool), or with per-language wrappers
  (`bin/sync-java.sh`, `bin/sync-python.sh`, etc.) which set host ==
  target for a single language.

**Phase 6: Cross-implementation verification**
- `bin/run-bootstrapping-demo.sh` generates every (host, target)
  combination and compares outputs, confirming each pair bootstraps.

All generation steps use `-K256M -A32M` RTS flags to avoid stack overflow.

The individual sync scripts can also be run separately during development. See the script reference below.

## Pre-release verification

Before tagging a release, run the cross-implementation verification script from the repository root:

```bash
./bin/verify-release.sh
```

This script checks:
1. **Version synchronization** — all version files match (including `VERSION`, Haskell, Java, Python, Scala, and bootstrapping resources)
2. **Haskell tests** — `stack test` in `heads/haskell`
3. **Java tests** — `./gradlew test` from the root (requires Java 11+)
4. **Python tests** — `pytest` plus `ruff check` and `ruff format --check`
5. **Scala tests** — `sbt test` in `packages/hydra-scala`
6. **Lisp tests** — runs `run-tests.sh` for each dialect (Clojure, Common Lisp, Emacs Lisp, Scheme)
7. **JSON kernel** — verifies the exported JSON kernel round-trips correctly

The script produces log files
(`verify-haskell.log`, `verify-ext.log`, `verify-java.log`, `verify-python.log`)
and a summary with pass/fail status.
All checks must pass before proceeding with the release.

## Updating the changelog

Update `CHANGELOG.md` before committing and tagging the release.
The format is inspired by [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

### Structure

Each release entry should include:

- A **version header** with the release date: `## [0.14.0] - 2026-03-29`
- A brief **summary paragraph** describing the theme of the release.
- A **Highlights** section with 3-4 bullet points calling out the most important changes.
- Categorized subsections as applicable:
  - **New Features** — new capabilities, grouped by area.
  - **Improvements** — enhancements to existing functionality.
  - **Bug Fixes** — corrected behavior, with enough detail to identify the issue.
  - **Documentation** — new or updated docs.

### Guidelines

- **Base entries on closed GitHub issues.**
  Start by reviewing closed issues for the release.
  Each significant issue should have a corresponding changelog entry.
- **Always include the issue number** (`#NNN`) so entries are traceable.
- **One line per item is usually enough.**
  The Highlights section provides context; the subsections are a concise inventory.
- **Don't repeat between sections.**
  If something is in Highlights, a brief line in New Features suffices — don't re-explain.
- **Don't list bug fixes for new features.**
  If a feature was introduced and debugged in the same release cycle, that's just implementation.
  Only list bugs that affect functionality present in a prior release.
- **List changes across all implementations**, not just Haskell.
- See previous entries in `CHANGELOG.md` for examples.

## Haskell releases

We have Haskell code in `packages/hydra-kernel/` (kernel DSL sources),
`packages/hydra-haskell/` (Haskell coder DSL sources),
`heads/haskell/` (runtime, code generation, and sync scripts),
and domain packages (`packages/hydra-pg/`, `packages/hydra-rdf/`, `packages/hydra-ext/`).
The following are Haskell-specific release steps:
* Set up your Haskell environment as described in the
  [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-haskell/README.md).
* Check for the latest LTS version of Stack [on Stackage](https://www.stackage.org),
  then bump `resolver: lts-xx.yy` in
  [heads/haskell/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/heads/haskell/stack.yaml)
  to this version.
  The next build may take some time, as a new version of GHC is downloaded and installed.
* Update dependency versions (starting with `base`) in
  [heads/haskell/package.yaml](https://github.com/CategoricalData/hydra/blob/main/heads/haskell/package.yaml)
  for compatibility with the new Stack LTS version,
  and also remove any no-longer-needed dependencies.
* Initiate the release of the Haskell head to Hackage
  (note that only the Haskell head is currently published to Hackage):
  * Run `stack sdist`.
  * Click the Upload link on the [Hackage page](https://hackage.haskell.org/upload),
    selecting the *.tar.gz which was just built.
    You will initially see "Documentation|Unavailable" on the published page
    even though the version is immediately updated;
    it apparently takes some time for the build to complete.
    You will see "Build|InstalOk" and "Documentation|Available" once it is done.
  * Check the Hackage release [here](https://hackage.haskell.org/package/hydra) when it is ready.

## Java releases

Hydra-Java is a **complete Hydra implementation** that passes all tests in the common test suite.
It requires Java 11 or later.

We have Java code in `packages/hydra-java` and `heads/java/`,
with a master Gradle build in the root directory
(see [build.gradle](https://github.com/CategoricalData/hydra/blob/main/build.gradle)
and [settings.gradle](https://github.com/CategoricalData/hydra/blob/main/settings.gradle)).
The following are Java-specific release steps:
* Set up your Java environment as described in the
  [Hydra-Java README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-java/README.md).
* Update the JavaDocs.
  * JavaDocs are automatically generated and deployed to GitHub Pages when a new tag is pushed
    (via the `pages.yml` GitHub Actions workflow).
    No manual steps are needed for JavaDoc publishing.
  * Check the updated hydra-java JavaDocs
    [here](https://categoricaldata.net/hydra/hydra-java/javadoc)
    after the tag is pushed.
* Publish `packages/hydra-java` to Maven Central
  via the [Central Portal](https://central.sonatype.com).
  * **One-time setup:** Generate a user token at
    [Central Portal - Account](https://central.sonatype.com/account)
    and add credentials to `gradle.properties` in the root directory
    (do NOT check this file in):
    ```
    sonatypeUsername=<token-username>
    sonatypePassword=<token-password>
    ```
  * **Publish both subprojects and close in a single invocation**
    (important -- running publish and close in separate invocations will fail
    because the plugin loses track of the staging repository):
    ```bash
    ./gradlew :hydra-java:publishToSonatype closeAndReleaseSonatypeStagingRepository
    ```
  * If you already published in separate invocations and need to close manually,
    you can use the staging API directly:
    ```bash
    # List open staging repositories
    TOKEN=$(echo -n "<username>:<password>" | base64)
    curl -s -H "Authorization: Bearer $TOKEN" \
      "https://ossrh-staging-api.central.sonatype.com/manual/search/repositories"

    # Close them (replace the IDs with the ones from the list)
    curl -s -X POST -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d '{"data":{"stagedRepositoryIds":["<repo-id-1>","<repo-id-2>"],"description":"Closing for release","autoDropAfterRelease":true}}' \
      "https://ossrh-staging-api.central.sonatype.com/service/local/staging/bulk/close"
    ```
  * Go to [Deployments](https://central.sonatype.com/publishing/deployments) in the Central Portal.
    Find the deployment(s), verify they have passed validation, then click "Publish".

It will take a short time (a couple of minutes) for validation,
and a longer time (as little as 15 minutes, or as much as nearly an hour) for promotion,
before you can find the release through [Maven Central](https://central.sonatype.com).
Hydra releases are [here](https://central.sonatype.com/search?q=net.fortytwo.hydra).

## Python releases

Hydra-Python is a **complete Hydra implementation** that passes all tests in the common test suite.
It requires Python 3.12 or later
and uses [uv](https://github.com/astral-sh/uv) for dependency management.

The following are Python-specific release steps:

* Set up your Python environment as described in the
  [Hydra-Python README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-python/README.md).
* Publish to conda-forge:
  * Hydra-Python will be distributed via [conda-forge](https://conda-forge.org)
    starting with the 0.13 release.
  * The feedstock is being set up via
    [staged-recipes PR #30887](https://github.com/conda-forge/staged-recipes/pull/30887).
  * Once the feedstock is established, new releases are published by updating the version and hash
    in the feedstock recipe,
    which triggers an automated build and publish to the `conda-forge` channel.
  * Users will install with: `conda install -c conda-forge hydra`
    (or the equivalent `mamba`/`pixi` command).

## Script reference

The scripts below are the ones you directly invoke during a release.
For a complete inventory of
all scripts and Stack executables (including internal ones called by the sync scripts), see the
[Implementation appendix](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md#appendix-build-scripts-and-executables).

| Script | Location | Purpose |
|--------|----------|---------|
| `bump-version.sh` | `bin/` | Bump version in `VERSION` file and propagate to all config files |
| `sync-all.sh` | `bin/` | Exhaustive regen: every package × every target, with tests. Fails fast. Supports `--no-tests`. |
| `sync-packages.sh` | `bin/` | Per-package orchestrator (Phase 1 → Phase 2 → Phase 3). Supports `--target`, `--from`, `--list`, `--no-tests`. |
| `sync.sh` | `bin/` | Matrix tool for prep before a bootstrapping run. Supports `--hosts`, `--targets`, `--no-tests`. |
| `sync-default.sh` | `bin/` | Shorthand for `sync.sh --hosts haskell,java,python --targets haskell,java,python`. |
| `sync-<lang>.sh` | `bin/` | Per-language wrapper (`sync-java.sh`, `sync-python.sh`, `sync-scala.sh`, `sync-clojure.sh`, `sync-scheme.sh`, `sync-common-lisp.sh`, `sync-emacs-lisp.sh`). Each sets host == target for one language. |
| `verify-release.sh` | `bin/` | Cross-implementation pre-release verification. |
| `update-javadoc.sh` | `bin/` | Regenerate JavaDoc HTML for `packages/hydra-java`. |
| `assemble-distribution.sh` | `heads/<lang>/bin/` | Layer 2 per-package assembler. Takes `<pkg>`, writes `dist/<lang>/<pkg>/`. Called by `sync-packages.sh`. |
| `test-distribution.sh` | `heads/<lang>/bin/` | Layer 2.5 per-target tester. |
| `transform-json-to-<lang>.sh` | `heads/haskell/bin/` | Layer 1 transform. Thin wrapper over `bootstrap-from-json` for one (pkg, source-set). |
| `transform-haskell-dsl-to-json.sh` | `heads/haskell/bin/` | Layer 1 transform. Supports `--package <pkg>` (one package) or `--all` (batch mode, one universe load). |
