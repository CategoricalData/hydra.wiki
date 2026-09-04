# Textual syntax by example

This page teaches Hydra's **native textual syntax** — the notation Hydra uses to print and parse terms
and types — by example. It is a learning and quick-reference companion; for the exhaustive, normative
grammar (precedence, escaping, canonical form), see the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).

The notation is produced by the `hydra.print.*` functions and read by `hydra.parse.*`. Every example
below is a term or type in that surface form.

> Note: the syntax is still stabilizing; a few forms in the specification are not yet emitted by the
> current printer (see the spec's migration-deltas appendix). This page reflects the intended surface
> syntax.

## 1. Literals

| Example | Meaning |
|---|---|
| `true`, `false` | booleans |
| `42:int32`, `-7:int64` | integers — **mandatory width suffix** (`int8`…`int64`, `uint8`…`uint64`, `bigint`) |
| `0.42:float32`, `2.5e10:float64` | floats — **mandatory precision suffix** (`float32`, `float64`) |
| `NaN:float64`, `Infinity:float32`, `-Infinity:float64`, `-0.0` | float special values |
| `3.14`, `-0.5`, `1.2e9`, `6.02e-23` | decimals — a bare number, **no suffix** (arbitrary precision) |
| `1.10` vs `1.1` | distinct decimals: scale is significant (trailing zeros preserved) |
| `"hello"` | string |
| `"aGVsbG8=":binary` | binary — a base64 string with the `binary` suffix |

An unsuffixed number is always a `decimal`; integers and floats always carry their `:width` suffix.

## 2. Collections

| Example | Type | Meaning |
|---|---|---|
| `[1:int32, 2:int32, 3:int32]` | `list<int32>` | list — square brackets |
| `[]` | | the empty list |
| `{1:int32, 2:int32}` | `set<int32>` | set — braces, no `=` in elements |
| `{}` | | the empty set |
| `{"a" = 1:int32, "b" = 2:int32}` | `map<string, int32>` | map — braces, `key = value` entries |
| `{=}` | | the empty map (distinguishes it from the empty set `{}`) |
| `given("hi")` | `optional<string>` | a present optional |
| `none` | `optional<t>` | an absent optional |

## 3. Products and sums

| Example | Type | Meaning |
|---|---|---|
| `(1:int32, "x")` | `(int32, string)` | pair — a binary product |
| `left(1:int32)` | `either<int32, t>` | either — the left case of a binary sum |
| `right("x")` | `either<t, string>` | either — the right case |
| `unit` | `unit` | the unit value |

## 4. Functions and application

| Example | Meaning |
|---|---|
| `λx. x` | identity lambda (parameter `x`, body `x`) |
| `λx:int32. add x 1:int32` | lambda with an explicit domain type |
| `add 1:int32 2:int32` | application — adjacency, left-associative (`add` applied to two args) |
| `f (g x)` | parenthesize to group a nested application |

Type-level polymorphism (System F operators; usually inserted by inference, but they have surface forms):

| Example | Meaning |
|---|---|
| `Λt. λx:t. x` | type-lambda: bind type variable `t`, then the value lambda |
| `f⟨int32⟩` | type application — supply a type argument (postfix, angle brackets) |

## 5. Local bindings (`let`)

```
let x := 1:int32,
    y := add x 2:int32
  in mul x y
```

`let` binds one or more names (mutually recursive — a binding may reference any binding in the same
`let`, including itself), then `in <body>`. A binding may carry an optional type scheme:

```
let f := λx:int32. add x 1:int32 in f 10:int32
```

## 6. Nominal types: records, unions, wrappers

Nominal terms **carry the name of the type** they construct or eliminate.

**Records** — construct with `record(TypeName){ field = term, … }`; project a field with
`project(TypeName){field}`:

```
record(example.Person){name = "Alice", age = 30:int32}

project(example.Person){name}          -- a function: Person → string
```

**Unions** — inject one variant with `inject(TypeName){variant = term}`; eliminate with
`case(TypeName){ variant = handler, … }` (an optional default handler is the wildcard field `_`,
written last):

```
inject(example.Color){red = unit}

case(example.Color){
  red = "stop",
  green = "go",
  _ = "caution"}
```

**Wrappers** (newtypes) — wrap with `wrap(TypeName){term}`; unwrap with `unwrap(TypeName)`:

```
wrap(example.Meters){100:int32}

unwrap(example.Meters)                  -- a function: Meters → int32
```

## 7. Annotations

An annotation attaches a metadata map to a term with postfix `@`:

```
x @{description = "the input value"}

f x @(compute meta)                     -- parenthesize a larger payload
```

Annotations are transparent to meaning (they do not change a term's type, reduction, or equality) and
round-trip through the syntax.

## 8. Type expressions

| Example | Meaning |
|---|---|
| `int32`, `string`, `boolean`, `decimal`, `binary` | literal types |
| `list<string>`, `set<int32>`, `map<string, int32>`, `optional<int32>` | collections |
| `(int32, string)` | pair type (binary product) |
| `either<string, int32>` | either type (binary sum) |
| `unit`, `void` | the unit type; the uninhabited bottom type |
| `int32 → string` | function type (right-associative: `a → b → c` = `a → (b → c)`) |
| `effect<int32>` | the type of an effectful computation producing an `int32` |
| `example.Person` | a reference to a named (nominal) type |
| `list<example.Person>` | composed |

**Type schemes** (polymorphism) use `forall` (`∀`) to bind type variables, and `⇒` for class
constraints:

```
forall t. list<t> → int32                 -- length, for any element type

forall t. (ordering t) ⇒ t → t → t        -- a constrained scheme (t must support ordering)
```

## 9. A worked example: a type and a value of it

A record type (as it appears in a schema) and a term inhabiting it:

```
-- type
record {name: string, age: int32, nicknames: list<string>}

-- a value of the corresponding named type example.Person
record(example.Person){
  name = "Alice",
  age = 30:int32,
  nicknames = ["Al", "Ally"]}
```

A small polymorphic function bound in a `let` (pairs are taken apart with the `hydra.lib.pairs`
primitives `first` and `second`, applied as ordinary functions):

```
let swap := λp. (hydra.lib.pairs.second p, hydra.lib.pairs.first p)
  in swap (1:int32, "x")
```

---

For the authoritative rules — operator precedence, name escaping (backticks), canonical spacing and
ordering, reserved words, and the full grammar — see the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).
For the underlying data model (what terms and types *are*), see the
[data model specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/data-model.md)
and the [Concepts](Concepts) page.
