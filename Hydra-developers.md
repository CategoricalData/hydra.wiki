This page is for developers of Hydra itself. See [Contributors](https://github.com/CategoricalData/hydra/graphs/contributors).

## Dependency tiers

Since Hydra generates much of its own source code, it is challenging to prevent circular dependencies.
To make things easier, we categorize Hydra source code into several **dependency tiers**, and enforce the simple rule that *code in a lower tier may not depend on code in a higher tier*:
* **tier-0 kernel modules**: generated sources consisting mainly of type definitions, including `hydra/core`, `hydra/graph`, etc. These are not allowed to depend on primitive functions.
* **tier-0 DSLs**: language-specific DSLs, such as Hydra-Haskell's [Types](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Types.hs) and [Terms](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Dsl/Terms.hs) DSLs, which depend only on tier-0 kernel modules. The kernel modules are not allowed to depend on the DSLs.
* **tier-1 primitive functions**: the implementation of these primitive functions are allowed to depend on tier-0 DSLs
* **tier-1 kernel modules**: generated code which is allowed to depend on (tier-1) primitive functions
* **tier-2 primitive functions**: the implementations are allowed to depend on tier-1 DSLs
* **tier-3 kernel modules**: generated code which is allowed to depend on tier-2 primitive functions. Kernel code is not allowed in higher tiers.
* **kernel sources**: these are the DSL-based definitions of tier-0, tier-1, tier-2, and tier-3 kernel code. For example, [Hydra/Sources/Core.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Core.hs) in Hydra-Haskell is the DSL-based definition of `hydra/core`, which is generated to produce the tier-0 [Hydra/Core.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/gen-main/haskell/Hydra/Core.hs) module in Haskell, the [hydra/core](https://github.com/CategoricalData/hydra/tree/main/hydra-java/src/gen-main/java/hydra/core) package in Java, etc.
* **tier-4 sources**: built-in language coders and utilities which are provided with Hydra
* **tier-5 code (aka third-party code)**: sources, generated code, and user-defined functions which are external to Hydra proper. Developers of third-party code may create their own dependency tiers within this one, but these are not specified by Hydra.


