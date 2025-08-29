# Hydra release process

All official Hydra implementations are maintained in a single repository, and their releases are synchronized, so that compatibility of different Hydra artifacts can be understood on the basis of their version numbers alone, regardless of the implementation language.
However, this makes it very important to maintain a unified and consistent release process.

At this stage in Hydra's development, the high-level process is still pretty simple:
1. Finalize any changes to the Hydra kernel (whose source of truth is the `Hydra/Sources/Kernel` directory in Hydra-Haskell).
1. Sync each implementation with the Hydra kernel SOT.
1. Finalize any implementation-specific changes.
1. Run the common test suite, as well as implementation-specific tests, in each implementation directory. Check any language-specific metrics like code coverage.
1. Update generated code and documentation in each implementation directory. Upload documentation if applicable.
1. Publish implementation-specific code artifacts.
1. Update the CHANGELOG.
1. Tag the release (e.g. `git tag 0.42 -m '0.42 release' [latest hash on main branch]`).

The following sections will cover implementation-specific release steps.

## Haskell releases

The following are Haskell-specific steps:
* Sync and finalize code changes as above.
* Bump "resolver: lts-xxx" in [hydra-haskell/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/stack.yaml) and [hydra-ext/stack.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/stack.yaml) to the latest LTS release.
* Update dependency versions (starting with 'base') in [hydra-haskell/package.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/package.yaml) and [hydra-ext/package.yaml](https://github.com/CategoricalData/hydra/blob/main/hydra-ext/package.yaml), and also remove any no-longer-needed dependencies.
* Run all of the tests (`stack test` in both hydra-haskell and hydra-ext).
* Bump the version in both package.yaml files as appropriate.
* Initiate the release of hydra-haskell to Hackage (see Hydra releases [here](https://hackage.haskell.org/package/hydra). Note that the Haskell code in hydra-ext is not currently published to Hackage):
  * Run `stack sdist`.
  * Click the Upload link on the [Hackage page](https://hackage.haskell.org/upload), selecting the *.tar.gz which was just built. You will initially see "Documentation|Unavailable" on the published page even though the version is immediately updated; it apparently takes some time for the build to complete. You will see "Build|InstalOk" and "Documentation|Available" once it is done.

## Hydra-Java releases

* Bump the version in build.sh as appropriate

