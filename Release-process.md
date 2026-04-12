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
| `VERSION` | `0.13.0` |
| `heads/haskell/package.yaml` | `version: 0.13.0` |
| `packages/hydra-ext/package.yaml` | `version: 0.13.0` |
| `packages/hydra-ext/demos/bootstrapping/resources/haskell/package.yaml` | `version: 0.13.0` |
| `build.gradle` (root) | `version = '0.13.0'` |
| `packages/hydra-ext/demos/bootstrapping/resources/java/build.gradle` | `version = '0.13.0'` |
| `heads/python/pyproject.toml` | `version = "0.13.0"` |
| `packages/hydra-ext/demos/bootstrapping/resources/python/pyproject.toml` | `version = "0.13.0"` |

The `./bin/verify-release.sh` script checks that all version strings match.

## Synchronizing all implementations

The `bin/sync-all.sh` script regenerates every generated artifact in the Hydra repository.
This is a long-running operation that runs six phases in order, stopping at the first error.
Use `--quick` to skip tests during iterative development.

**Phase 1: Generate Haskell from DSL** (in `packages/hydra-haskell`)
1. Generate kernel modules (`update-haskell-kernel`)
2. Generate kernel test modules (`update-kernel-tests`)
3. Generate eval lib modules (`update-haskell-eval-lib`)
4. Generate encoder/decoder source modules (`update-haskell-sources`)
5. Regenerate kernel modules (to pick up the new encoder/decoder sources)
6. Generate generation tests (`update-generation-tests`)
7. Run `stack test` (skipped with `--quick`)
8. Export and verify the JSON kernel (`update-json-kernel`, `update-json-main`, `verify-json-kernel`)
9. Generate JSON manifest (`update-json-manifest`)

Each generation step is followed by a `stack build` to ensure subsequent steps see the updated files.

**Phase 2: Synchronize Hydra-Ext** (in `packages/hydra-ext`)
- Regenerate ext Haskell modules and export ext modules to JSON (`sync-ext.sh`)

**Phase 3: Synchronize Java** (in `packages/hydra-ext`)
- Generate all Java artifacts from JSON via `bootstrap-from-json` and run Java tests (`sync-java.sh`)

**Phase 4: Synchronize Python** (in `packages/hydra-ext`)
- Generate all Python artifacts from JSON via `bootstrap-from-json` and run Python tests (`sync-python.sh`)

**Phase 5: Synchronize Scala** (in `packages/hydra-ext`)
- Generate all Scala artifacts from JSON, compile, and run Scala tests (`sync-scala.sh`)

**Phase 6: Synchronize Lisp** (in `packages/hydra-ext`)
- Generate all Lisp artifacts from JSON for Clojure, Common Lisp, Emacs Lisp, and Scheme (`sync-lisp.sh`)
- Run tests for each dialect (skipped with `--quick`)
- Restores portable alist-based gen-main lib files for Scheme after generation

All generation steps use `-K256M -A32M` RTS flags to avoid stack overflow.

The individual sync scripts can also be run separately during development. See the script reference below.

## Pre-release verification

Before tagging a release, run the cross-implementation verification script from the repository root:

```bash
./bin/verify-release.sh
```

This script checks:
1. **Version synchronization** — all version files match (including `VERSION`, Haskell, Java, Python, Scala, and bootstrapping resources)
2. **Haskell tests** — `stack test` in both `packages/hydra-haskell` and `packages/hydra-ext`
3. **Java tests** — `./gradlew test` from the root (requires Java 11+)
4. **Python tests** — `pytest` plus `ruff check` and `ruff format --check`
5. **Scala tests** — `sbt test`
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

We have Haskell code in two directories: `packages/hydra-haskell` and `packages/hydra-ext`.
The following are Haskell-specific release steps:
* Set up your Haskell environment as described in the
  [Hydra-Haskell README](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-haskell/README.md).
* Check for the latest LTS version of Stack [on Stackage](https://www.stackage.org),
  then bump "resolver: lts-xx.yy" in
  [hydra-haskell/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/heads/haskell/stack.yaml)
  and [hydra-ext/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-ext/stack.yaml)
  to this version.
  The next build may take some time, as a new version of GHC is downloaded and installed.
* Update dependency versions (starting with 'base') in
  [hydra-haskell/package.yaml](https://github.com/CategoricalData/hydra/blob/main/heads/haskell/package.yaml)
  and [hydra-ext/package.yaml](https://github.com/CategoricalData/hydra/blob/main/packages/hydra-ext/package.yaml)
  for compatibility with the new Stack LTS version,
  and also remove any no-longer-needed dependencies.
* Initiate the release of packages/hydra-haskell to Hackage
  (note that the Haskell code in packages/hydra-ext is not currently published to Hackage):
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

We have Java code in two directories: `packages/hydra-java` and `packages/hydra-ext`,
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
    and the updated hydra-ext JavaDocs
    [here](https://categoricaldata.net/hydra/hydra-ext/javadoc/) after the tag is pushed.
* Publish `packages/hydra-java` and `packages/hydra-ext` to Maven Central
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
    ./gradlew :hydra-java:publishToSonatype :hydra-ext:publishToSonatype closeAndReleaseSonatypeStagingRepository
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
| `sync-all.sh` | `bin/` | Run all sync scripts in order (Haskell, Ext, Java, Python, Scala, Lisp). Supports `--quick`. |
| `verify-release.sh` | `bin/` | Cross-implementation pre-release verification (all implementations) |
| `update-javadoc.sh` | `bin/` | Regenerate JavaDoc HTML for `packages/hydra-java` and `packages/hydra-ext` |
| `sync-haskell.sh` | `heads/haskell/bin/` | Regenerate all Haskell artifacts in the correct order. Supports `--quick`. |
| `sync-ext.sh` | `packages/hydra-ext/bin/` | Regenerate ext Haskell modules and JSON exports. |
| `sync-java.sh` | `packages/hydra-ext/bin/` | Regenerate all Java artifacts from JSON SOT. Supports `--quick`. |
| `sync-python.sh` | `packages/hydra-ext/bin/` | Regenerate all Python artifacts from JSON SOT. Supports `--quick`. |
| `sync-scala.sh` | `packages/hydra-ext/bin/` | Regenerate all Scala artifacts from JSON SOT. |
| `sync-lisp.sh` | `packages/hydra-ext/bin/` | Regenerate all Lisp artifacts (4 dialects) from JSON SOT. Supports `--dialects`. |
