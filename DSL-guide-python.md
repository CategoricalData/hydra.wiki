# Hydra DSL Guide (Python)

This guide explains Hydra's domain-specific language (DSL) utilities for constructing types and terms in Python.

**Note**: This guide is for Hydra-Python users who want to work with Hydra types and terms programmatically.
For the comprehensive Haskell DSL guide (including metaprogramming and kernel development), see [DSL Guide (Haskell)](DSL-guide.md).

## Prerequisites

**Before using the DSL utilities**, you should:
- Understand Hydra's core concepts: [Concepts](Concepts.md)
- Know basic Python syntax
- Have set up Hydra-Python locally (see [Hydra-Python README](https://github.com/CategoricalData/hydra/tree/main/hydra-python))

## Overview

Hydra-Python provides several modules for working with Hydra types and terms:

- **`hydra.dsl.types`** - Constructors for building `Type` instances
- **`hydra.dsl.terms`** - Constructors for building `Term` instances
- **`hydra.dsl.frozen_dict`** - Immutable dictionary for Hydra maps
- **`hydra.dsl.maybe`** - Optional value handling

## Quick Start

### Constructing Types

```python
from hydra.core import Type, FieldType, Name
import hydra.dsl.types as T

# Primitive types
string_type = T.string()
int32_type = T.int32()
boolean_type = T.boolean()

# List type
string_list_type = T.list_(T.string())

# Record type
person_type = T.record([
    FieldType(Name("name"), T.string()),
    FieldType(Name("age"), T.int32())
])

# Function type
greet_type = T.function(person_type, T.string())

# Maybe (optional) type
maybe_int_type = T.optional(T.int32())
```

### Constructing Terms

```python
from hydra.core import Term, Field, Name
import hydra.dsl.terms as Terms

# Literals
hello = Terms.string("hello")
answer = Terms.int32(42)
flag = Terms.boolean(True)

# Lists
numbers = Terms.list_([
    Terms.int32(1),
    Terms.int32(2),
    Terms.int32(3)
])

# Records
person = Terms.record(Name("Person"), [
    Field(Name("name"), Terms.string("Alice")),
    Field(Name("age"), Terms.int32(30))
])

# Functions (lambdas)
identity = Terms.lambda_("x", Terms.variable("x"))

# Function application
applied = Terms.apply(identity, Terms.int32(42))
```

## Working with Union Types

Hydra-Python uses dataclasses with a `value` field for union types. Pattern matching is done using `match` statements (Python 3.10+) or `isinstance` checks.

### Pattern Matching (Python 3.10+)

```python
from hydra.core import Term

def describe(term: Term) -> str:
    match term:
        case Term.Literal(value):
            return "A literal value"
        case Term.List(value):
            return f"A list with {len(value)} elements"
        case Term.Record(value):
            return f"A record of type {value.type_name}"
        case _:
            return "Some other term"
```

### Pattern Matching (Pre-3.10)

```python
from hydra.core import Term

def describe(term: Term) -> str:
    if isinstance(term, Term.Literal):
        return "A literal value"
    elif isinstance(term, Term.List):
        return f"A list with {len(term.value)} elements"
    elif isinstance(term, Term.Record):
        return f"A record of type {term.value.type_name}"
    else:
        return "Some other term"
```

### Creating Union Values

```python
from hydra.core import Term, Literal

# Create a Term.Literal
literal = Term.Literal(Literal.String_("hello"))

# Create a Term.List
list_term = Term.List([
    Terms.int32(1),
    Terms.int32(2)
])

# Create a Maybe value
just_value = Terms.just(Terms.int32(42))
nothing_value = Terms.nothing()
```

## The Flow Monad

Hydra computations use the `Flow` monad for state, error handling, and logging.

```python
from hydra.compute import Flow, FlowState, unFlow, emptyTrace
from hydra.dsl.flows import pure, map_, bind

# Create a pure Flow
pure_flow = pure("result")

# Map over a Flow
mapped = map_(lambda s: len(s), pure_flow)

# Bind (flatMap) flows
def process(value):
    return pure(value + " processed")

bound = bind(flow1, process)

# Run a Flow and extract result
state = unFlow(flow, graph, emptyTrace())
if state.value is not None:
    result = state.value
else:
    messages = state.trace.messages
    # Handle failure
```

## Primitive Functions

Hydra provides primitive functions in the `hydra.lib.*` modules:

```python
from hydra.lib.strings import cat, length, to_upper
from hydra.lib.lists import map_ as list_map, head
from hydra.lib.math import add, mul

# String operations
upper = to_upper("hello")  # "HELLO"
len_ = length("hello")      # 5
joined = cat(["one", "two", "three"])  # "onetwothree"

# List operations
mapped = list_map(lambda x: x * 2, [1, 2, 3])  # [2, 4, 6]
first = head([1, 2, 3])  # Maybe.Just(1)

# Math operations
sum_ = add(2, 3)  # 5
product = mul(4, 5)  # 20
```

## Type Inference and Checking

```python
from hydra.inference import infer_type
from hydra.checking import check_type

# Infer the type of a term
inferred_type_flow = infer_type(term)

# Check that a term has an expected type
checked_flow = check_type(term, expected_type)
```

## Working with FrozenDict

Hydra maps use `FrozenDict` for immutability:

```python
from hydra.dsl.frozen_dict import FrozenDict

# Create a FrozenDict
d = FrozenDict({"key1": "value1", "key2": "value2"})

# Access values (immutable)
value = d["key1"]

# Create modified copy
d2 = FrozenDict({**d, "key3": "value3"})
```

## Best Practices

1. **Use the DSL utilities** (`hydra.dsl.types`, `hydra.dsl.terms`) rather than constructing AST nodes directly
2. **Use pattern matching** (Python 3.10+) for clean union type handling
3. **Handle Flow results** by checking `state.value is not None`
4. **Use type hints** for better IDE support and documentation
5. **Import primitive functions** from `hydra.lib.*` modules

## Examples in the Codebase

- **`hydra/dsl/`** - DSL utility modules
- **`hydra/lib/`** - Primitive function implementations
- **`src/test/python/`** - Test cases demonstrating various patterns

## Related Documentation

- [DSL Guide (Haskell)](DSL-guide.md) - Comprehensive DSL guide for kernel development
- [Concepts](Concepts.md) - Core Hydra concepts
- [Implementation](Implementation.md) - Implementation details
- [Hydra-Python README](https://github.com/CategoricalData/hydra/tree/main/hydra-python) - Getting started

---

This guide covers the essential aspects of working with Hydra's DSL in Python. For more examples, explore the `hydra-python/src/` directory in the codebase.
