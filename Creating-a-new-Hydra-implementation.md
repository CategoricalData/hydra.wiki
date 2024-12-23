Hydra currently has implementations in Haskell ([Hydra-Haskell](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell)) and Java ([Hydra-Java](https://github.com/CategoricalData/hydra/tree/main/hydra-java)).
Hydra-Haskell is more *complete* than Hydra-Java, in that it implements the entire [Hydra Kernel](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Kernel.hs), although Hydra-Java has a number of utilities which Hydra-Haskell does not.
Another criterion for completeness is that the implementation supports the entire [Hydra standard library](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Lib), which both Hydra-Haskell and Hydra-Java do.

Prior to the 1.0 release, Hydra will have at least two *complete* implementations, but possibly more. The following is a rough guide to creating a Hydra implementation in a new host language, like [Python](https://github.com/CategoricalData/hydra/issues/66) or [C#](https://github.com/CategoricalData/hydra/issues/139).


## Step 1: create the syntax model

The very first thing you should do when undertaking a new implementation is to define the syntax of the host language using Hydra's native data model, Hydra Core.
This syntax model will be the foundation of everything which follows, so it is essential to get it right.
Some considerations to keep in mind:
* Always rely on an existing source of truth for the syntax, such as an existing BNF grammar or reference documentation. These existing sources of truth can always be found for mainstream languages. Don't reinvent the wheel.
* There may be different sources of truth for a given language. Choose the one which is the most standard, or the best fit for your application. Also consider whether the source of truth will be supported and maintained over time.
* Languages may change over time; be sure to note the version (if any) or timestamp at which the source of truth was retrieved, along with a URL, in the documentation for your new syntax model.

Look at other syntax models for inspiration, such as the one [for Haskell](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Tier4/Ext/Haskell/Ast.hs) and the one [for Java](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Tier4/Ext/Java/Syntax.hs).
Note that the Haskell syntax model was written first, and was based on a third-party library ([haskell-tools-ast](https://hackage.haskell.org/package/haskell-tools-as)) which has not been updated since 2019.
The Java syntax model is newer, and follows the above advice of using a specific version of a standardized grammar as the source of truth.

It is a good idea to copy the entire source of truth verbatim, then enclose it in comments and add the Hydra type definitions inline beneath the corresponding productions in the SoT; this will be useful later when cross-referencing the SoT or making updates.

Programming language grammars are usually quite large, so creating the Hydra syntax model may be one of the most time-consuming steps in this process.
Utilizing an LLM-based tool like ChatGPT or GitHub Copilot can greatly speed up this process, although you must carefully check and correct their output at every point; you will find that there are many design decisions which only you can make.

## Step 2: create a coder

Now that you have a model for your target language, you need a way of mapping native Hydra expressions into that language.
You can split this task into three parts: a coder (this step), a set of language constraints (step #3), and a serializer (step #4).

A central idea of Hydra is that the kernel should be defined once, in a Hydra DSL, and then mapped into specific host languages using language-specific *coders*.
Currently, the Hydra kernel and also the language coders are written in Haskell.
See the [Haskell coder](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Ext/Haskell/Coder.hs) and the [Java coder](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Ext/Java/Coder.hs), and note that there are also many coders for [other languages](https://github.com/CategoricalData/hydra/tree/main/hydra-haskell/src/main/haskell/Hydra/Ext) in which we do not have Hydra implementations; even more can be found in [Hydra-Ext](https://github.com/CategoricalData/hydra/tree/main/hydra-ext/src/main/haskell/Hydra/Ext).

In terms of implementing Hydra in a new language, the purpose of creating a language coder is that all of the Hydra kernel code which is written in a Hydra DSL can be automatically ported to the new language, saving work and ensuring parity across implementations.
The coder can then also be used to port other, non-kernel code.

While step #1 might have been very time-consuming but relatively simple, step #2 is more complex.
LLMs will be of more limited usefulness here.
Your coder must operate both at the type level (mapping Hydra type expressions into equivalent class or interface definitions in the target language) and also at the term level (mapping Hydra term expressions into equivalent values, data structures, and executable code).
Writing such a coder is one of the most challenging development tasks in Hydra, and this simple guide will not attempt to break it down into a step-by-step recipe. However, some notes:
* The top-level structure of these coders conform to a standard API; see how the coders are called from [Codegen.hs](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Codegen.hs).
* The coder only needs to be unidirectional; for programming language coders, we are usually not interested in mapping native programs in the target language back into Hydra Core.
* There will usually be a helper object, e.g. called "namespaces" or "aliases", which is passed into each function that deals with qualified names.
* The greater the semantic distance between Hydra Core and the target language, the larger and more complex the coder will need to be. For example, Haskell is very close to Hydra Core, so the Haskell coder is just over 500 lines of code. Java is more remote, and requires more than 1500 lines of code.

Anyway, good luck to you.
When you are done, proceed to step #3.

## Step 3: define language constraints

Characterizing a target language in terms of constraints (supported and unsupported type/term expressions) allows Hydra to do much of the work of adapting types and terms so they can be expressed in that language.
In principle, this should really be step 2, but in practice it may be necessary to get to know the target language by writing the coder before formally defining the constraints.
A language is given a unique name like "haskell" or "java" and characterized by:
* Supported type variants (type constructors). E.g. Haskell supports both record types like `LatLon {lat :: Double, lon :: Double}` and product types like `(Double, Double)`, whereas Java only supports the former.
* Supported term variants. Similar to supported type variants. While some data languages, like JSON or Protobuf, may be very constrained in their term expressions (e.g. no functions, no variables, etc.) a Hydra host language will need to support all of the lambda calculus constructors, plus term variants (like list, map, etc.) for all supported type variants (like list, map, etc.).
* Supported function variants. A Hydra host language must support all three (eliminations, lambdas, and primitives).
* Supported elimination variants (e.g. for projections, injections, folds, etc.). These will generally mirror the supported term variants.
* Supported literal variants. The options are binary, boolean, integer, float, and string. Only the last of these is strictly required, but a typical host language would include all five.
* Supported integer variants. The options are 8- to 64-bit signed and unsigned integers, as well as big integers. None are required; include as many as have a natural counterpart in the host language. For example, 16-bit signed integers in Java are called `short`, while big integers are called `BigInteger`.
* Supported floating-point variants. Similar to integer variants, but there are only three options: 32-bit and 64-bit floating-point numbers (i.e. float and double), as well as big float.

Language constraints are defined for every language coder in Hydra; see the pointers above.
The Haskell language constraints are defined [here](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Ext/Haskell/Language.hs), and the Java language constraints are defined using the Haskell DSL [here](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Sources/Tier4/Ext/Java/Language.hs).
It is preferable to use the DSL, as that allows the language constraints to be propagated into each Hydra implementation.

## Step 4: create the serializer

Now that you have the coder and the language constraints which allow you to map Hydra Core expressions into an abstract syntax tree for your language, you need to also map the abstract syntax tree into a concrete syntax.
Compared to some of the steps above, this is one of the conceptually simplest tasks, and requires little explanation.
It will be helpful to re-use the built-in [Hydra.Ast](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/gen-main/haskell/Hydra/Ast.hs) and [Hydra.Tools.Serialization](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Tools/Serialization.hs) modules here.
See the [Haskell SerDe](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Ext/Haskell/Serde.hs) and the [Java SerDe](https://github.com/CategoricalData/hydra/blob/main/hydra-haskell/src/main/haskell/Hydra/Ext/Java/Serde.hs) as helpful examples.
Note that while "SerDe" stands for "serializer and deserializer", you will only need the former; we have no need to map *from* expressions in the target language, as noted above.

## Step 5: Everything else!

This section will be expanded. The major tasks include:
* Implementing Hydra's standard library of primitive functions (or the subset of it which is sufficient for your application)
* Defining type, term, decoding, and flow DSLs
* Filling in gaps in the generated Hydra kernel code in your language, depending on the application
* Adding language-specific utilities as appropriate
* Writing a runner for Hydra's standardized test suite
