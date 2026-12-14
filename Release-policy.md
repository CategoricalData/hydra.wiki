# Release policy

This page covers release **policy**: what a release means, what is coordinated across
implementations, the versioning scheme, and where Hydra is published. For the **procedure** —
exact commands, script arguments, per-platform publish steps, and the changelog-writing
conventions — see
[docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md),
the authoritative source for *how* to cut a release.

All official Hydra implementations are maintained in a single repository,
and their releases are synchronized,
so that compatibility of different Hydra artifacts can be understood
on the basis of their version numbers alone, regardless of the implementation language.
However, this makes it very important to maintain a unified and consistent release process.

As of late 2026, nine complete Hydra hosts pass the hydra-kernel test suite: Hydra-Haskell, Hydra-Java,
Hydra-Python, Hydra-Scala, Hydra-TypeScript, Hydra-Clojure, Hydra-Common Lisp, Hydra-Scheme, and Hydra-Emacs Lisp.
The four Lisp dialects share a single coder and serializer. Hydra-TypeScript graduated to a full
head under [#126](https://github.com/CategoricalData/hydra/issues/126); Hydra-Go remains a head bud
(generator works, runtime partial).

## What a release is

A Hydra release is a single, coordinated version of *all* implementations cut from the `main`
branch at once. Because the kernel and every host are generated from one set of sources, a release
is a snapshot in which every implementation agrees: the same version number denotes the same
kernel, the same standard library, and the same behavior across every language.

Releases follow [semantic versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`). While Hydra is
pre-1.0, minor versions may carry breaking changes; patch releases are reserved for fixes that do
not change the kernel surface.

From 1.0 onward, the consumed surfaces are frozen and the compatibility rules are normative: what
a 1.x release may change (the additivity calculus), how deprecations and renames are expressed
(`LifecycleInfo` plus forwarding-term aliases), and how the rules are enforced (a release-gating
schema-diff that refuses any incompatible change in a 1.x line) are specified in
[Backward compatibility and deprecation](https://github.com/CategoricalData/hydra/blob/main/docs/specification/compatibility.md)
in the specification. In short: within 1.x, additive changes and deprecations are allowed, removals
and other breaking changes are 2.0 events, and a deprecated surface is never removed before the
next major release.

## Version synchronization

All implementations share a **single version number**. There is no per-language versioning: a
consumer can pair `hydra-kernel` artifacts across Haskell, Java, Python, and the other hosts purely
by matching version strings. The canonical version lives in `hydra.json` at the repository root as
the `currentVersion` field and is propagated to every per-language build descriptor by
`bin/bump-version.sh` before a release is cut.

This single-version invariant is the reason the release process is centralized and gated: a release
is not done until *every* implementation has been regenerated, tested, and verified consistent at
the new version.

`hydra.json` carries a second, independent version field, `hostVersion` (with an optional per-host
`hostOverrides` map). This is *not* a release-version concern: it records which previously
published host the build depends on when generating distributions, and is the basis of the build
cache's transform identity (see the [build system docs][build-system]). It is bumped separately by
`bin/bump-host-version.sh` and is normally left untouched during a release.

[build-system]: https://github.com/CategoricalData/hydra/blob/main/docs/build-system.md

## Where Hydra is published

Starting with 0.16, every language ships **per-package distributions** rather than one monolithic
artifact, so consumers depend only on the packages they need and transitive resolution pulls the
rest:

| Registry | Packages (0.18) | Notes |
|----------|-----------------|-------|
| [Hackage](https://hackage.haskell.org/package/hydra) (Haskell) | Every Hydra Haskell package, per-package: `hydra-kernel`, `hydra-jvm`, the per-language coder packages, `hydra-pg`, `hydra-rdf`, and the `hydra` umbrella | Published leaves-first; the `hydra` umbrella re-exports the kernel surface plus `moduleToHaskell`. Per-package coder/pg/rdf publishing began with 0.17.x (#376). |
| [Maven Central](https://central.sonatype.com/search?q=net.fortytwo.hydra) (Java) | `hydra-kernel`, `hydra-jvm`, `hydra-java`, `hydra-pg`, `hydra-rdf`, and the other coder packages | Group `net.fortytwo.hydra.java` (#519); transitive POM resolution. |
| [Maven Central](https://central.sonatype.com/search?q=net.fortytwo.hydra.scala) (Scala 3) | Same set as Java (minus `hydra-pg`), with sbt's `_3` suffix | Group `net.fortytwo.hydra.scala` (#519); first published at 0.17.0. |
| [PyPI](https://pypi.org/) / [conda-forge](https://github.com/conda-forge/hydra-python-feedstock) (Python) | `hydra-kernel`, `hydra-rdf`, `hydra-pg`, `hydra-python` | PEP 420 implicit namespace packages; conda multi-output feedstock. |
| [npm](https://www.npmjs.com/package/hydra-kernel) (TypeScript) | `hydra-kernel`, `hydra-typescript`, `hydra-pg`, `hydra-rdf` | ESM with bundled type declarations; first published at 0.17.0. |

The published set is always **dependency-closed** — a published package never depends on an
unpublished Hydra package.

## Breaking kernel changes ship a JSON migration

Every breaking change to a kernel type ships, in the same release, a JSON-level transformation from the old
representation to the new.
Each migration is identified by (from-version, to-version, change); migrations compose in order and are tested on
fixtures (old input in, expected new output out).
The `hydra-migrate` command applies the chain between two versions to a project's `.hydra` sources and module JSON.
Release notes list each migration.
See [the kernel-change recipe](https://github.com/CategoricalData/hydra/blob/main/docs/recipes/extending-hydra-core.md#step-13-ship-a-json-migration).

## Release index

Published releases, with their tags, changelog headings, and package links, are catalogued on the
[Releases](https://github.com/CategoricalData/hydra/wiki/Releases) page.

## How to cut a release

The full procedure — version bump, full regeneration, `prepare-release.sh` verification,
changelog conventions, tagging, and per-platform publishing (Hackage / Maven Central / PyPI /
conda-forge) — is documented step by step in
[docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md).
