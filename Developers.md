This page is for developers of Hydra itself.
See [Contributors](https://github.com/CategoricalData/hydra/graphs/contributors).

## Getting oriented

- **[[Code organization]]** -- the `packages/`, `heads/`, `overlay/`, `dist/` layout, directory structure per implementation
- **[[Coding style]]** -- guiding principles, definition ordering, import conventions, common mistakes
- **[[Concepts]]** -- core concepts, type system, design principles
- **[Implementation guide](https://github.com/CategoricalData/hydra/blob/main/docs/implementation.md)** --
  architecture deep-dive: kernel modules, DSL system, primitives, coders, bootstrap process

## Common tasks

- **[Developer recipes](https://github.com/CategoricalData/hydra/blob/main/docs/recipes/index.md)** --
  step-by-step guides for adding primitives, extending core types, promoting code, refactoring,
  code generation, and more
- **[DSL guide](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide.md)** --
  comprehensive Haskell DSL reference
  (also available for [Java](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide-java.md),
  [Python](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide-python.md),
  and [Scala](https://github.com/CategoricalData/hydra/blob/main/docs/dsl-guide-scala.md))
- **[Hydra lexicon](https://github.com/CategoricalData/hydra/blob/main/docs/hydra-lexicon.txt)** --
  complete listing of all kernel types and primitive function signatures
- **[Troubleshooting](https://github.com/CategoricalData/hydra/blob/main/docs/troubleshooting.md)** --
  debugging strategies and common errors

## Testing and benchmarking

- **[[Testing]]** -- hydra-kernel test suite, test runners, test categories
- **[[Benchmarking]]** -- cross-implementation performance measurement

## Releases

See [docs/release-workflow.md](https://github.com/CategoricalData/hydra/blob/main/docs/release-workflow.md)
for the full release procedure, including version synchronization, sync scripts, and publishing to
Hackage, Maven Central, and PyPI. For release policy and the versioning scheme, see [[Release-policy]];
for the published-artifact index, see [[Releases]].
