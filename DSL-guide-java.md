# Hydra DSL Guide (Java)

This guide explains Hydra's domain-specific language (DSL) utilities for constructing types and terms in Java.

**Note**: This guide is for Hydra-Java users who want to work with Hydra types and terms programmatically.
For the comprehensive Haskell DSL guide (including metaprogramming and kernel development), see [DSL Guide (Haskell)](DSL-guide.md).

## Prerequisites

**Before using the DSL utilities**, you should:
- Understand Hydra's core concepts: [Concepts](Concepts.md)
- Know basic Java syntax
- Have built Hydra-Java locally (see [Hydra-Java README](https://github.com/CategoricalData/hydra/tree/main/hydra-java))

## Overview

Hydra-Java provides several utility classes for working with Hydra types and terms:

- **`hydra.dsl.Types`** - Constructors for building `Type` instances
- **`hydra.dsl.Terms`** - Constructors for building `Term` instances
- **`hydra.util.Maybe`** - Optional value handling
- **`hydra.util.Either`** - Sum type for error handling
- **`hydra.util.Tuple`** - Pair/tuple utilities

## Quick Start

### Constructing Types

```java
import hydra.core.*;
import hydra.dsl.Types;

// Primitive types
Type stringType = Types.string();
Type int32Type = Types.int32();
Type booleanType = Types.boolean_();

// List type
Type stringListType = Types.list(Types.string());

// Record type
Type personType = Types.record(
    new FieldType(new Name("name"), Types.string()),
    new FieldType(new Name("age"), Types.int32())
);

// Function type
Type greetType = Types.function(personType, Types.string());

// Maybe (optional) type
Type maybeIntType = Types.optional(Types.int32());
```

### Constructing Terms

```java
import hydra.core.*;
import hydra.dsl.Terms;

// Literals
Term hello = Terms.string("hello");
Term answer = Terms.int32(42);
Term flag = Terms.boolean_(true);

// Lists
Term numbers = Terms.list(
    Terms.int32(1),
    Terms.int32(2),
    Terms.int32(3)
);

// Records
Term person = Terms.record(new Name("Person"),
    new Field(new Name("name"), Terms.string("Alice")),
    new Field(new Name("age"), Terms.int32(30))
);

// Functions (lambdas)
Term identity = Terms.lambda("x", Terms.variable("x"));

// Function application
Term applied = Terms.apply(identity, Terms.int32(42));
```

## Working with Union Types

Hydra-Java uses the visitor pattern for union types. Each union type has:
- A `Visitor<R>` interface with a `visit` method for each variant
- A `PartialVisitor<R>` with default handling via `otherwise`

### Pattern Matching

```java
import hydra.core.*;

// Pattern match on a Term
String describe(Term term) {
    return term.accept(new Term.PartialVisitor<String>() {
        @Override
        public String visit(Term.Literal instance) {
            return "A literal value";
        }

        @Override
        public String visit(Term.List instance) {
            return "A list with " + instance.value.size() + " elements";
        }

        @Override
        public String otherwise(Term instance) {
            return "Some other term";
        }
    });
}
```

### Creating Union Values

```java
// Create a Term.Literal
Term literal = new Term.Literal(new Literal.String_("hello"));

// Create a Term.List
Term list = new Term.List(Arrays.asList(
    Terms.int32(1),
    Terms.int32(2)
));

// Create a Maybe value
Term justValue = Terms.just(Terms.int32(42));
Term nothingValue = Terms.nothing();
```

## The Flow Monad

Hydra computations use the `Flow` monad for state, error handling, and logging.

```java
import hydra.compute.*;
import hydra.tools.FlowException;

// Create a pure Flow
Flow<Graph, String> pureFlow = Flows.pure("result");

// Map over a Flow
Flow<Graph, Integer> mapped = Flows.map(s -> s.length(), pureFlow);

// Bind (flatMap) flows
Flow<Graph, String> bound = Flows.bind(flow1, value ->
    Flows.pure(value + " processed")
);

// Run a Flow and extract result
try {
    String result = Flows.fromFlow(graph, flow);
} catch (FlowException e) {
    // Handle failure
}
```

## Primitive Functions

Hydra provides primitive functions in the `hydra.lib.*` packages:

```java
import hydra.lib.strings.Strings;
import hydra.lib.lists.Lists;
import hydra.lib.math.Math;

// String operations
String upper = Strings.toUpper("hello");  // "HELLO"
int len = Strings.length("hello");        // 5

// List operations
List<Integer> mapped = Lists.map(x -> x * 2, Arrays.asList(1, 2, 3));
Optional<Integer> head = Lists.head(numbers);

// Math operations
int sum = Math.add(2, 3);  // 5
```

## Type Inference and Checking

```java
import hydra.inference.Inference;
import hydra.checking.Checking;

// Infer the type of a term
Flow<Graph, Type> inferredType = Inference.inferType(term);

// Check that a term has an expected type
Flow<Graph, Term> checked = Checking.checkType(term, expectedType);
```

## Best Practices

1. **Use the DSL utilities** (`Types`, `Terms`) rather than constructing AST nodes directly
2. **Prefer visitors** for pattern matching over `instanceof` checks
3. **Use PartialVisitor** when you only care about a few variants
4. **Handle Flow failures** with try-catch around `Flows.fromFlow`
5. **Leverage generated field constants** (e.g., `_Person_name`) for type-safe field access

## Examples in the Codebase

- **`hydra/tools/`** - Utility classes showing DSL usage
- **`hydra/test/`** - Test cases demonstrating various patterns
- **`hydra/lib/`** - Primitive function implementations

## Related Documentation

- [DSL Guide (Haskell)](DSL-guide.md) - Comprehensive DSL guide for kernel development
- [Concepts](Concepts.md) - Core Hydra concepts
- [Implementation](Implementation.md) - Implementation details
- [Hydra-Java README](https://github.com/CategoricalData/hydra/tree/main/hydra-java) - Getting started

---

This guide covers the essential aspects of working with Hydra's DSL in Java. For more examples, explore the `hydra-java/src/main/java/hydra/` directory in the codebase.
