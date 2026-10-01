# Textual syntax by example

This page teaches Hydra's **native textual syntax** — the notation Hydra uses to print and parse terms
and types — by example. It is a learning and quick-reference companion; for the exhaustive, normative
grammar (precedence, escaping, canonical form), see the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).

The notation is produced by the `hydra.core.print.*` functions; a general textual-syntax parser is planned
(#497) but not yet part of the kernel. Most people
start by writing **type definitions**, so types come first (§§1–5), then **terms** — values (§§6–11).

> Note: the syntax is still stabilizing; a few forms in the specification are not yet emitted by the
> current printer (see the spec's migration-deltas appendix). This page reflects the intended surface
> syntax.

---

# Part I — Types

## 1. Defining a type

A type definition is a **(name, type)** pair, written with `:=` — the type-level analogue of a `let`
binding:

```
Person := record{firstName: string, lastName: string, age: int32}
```

`Person` is the name being defined; the right-hand side is the type. (`:=` for type definitions is a
convenience form, not yet part of the normative grammar; the underlying model is a name paired with a
type.) The rest of this section shows what can appear on the right-hand side.

## 2. Literal and simple types

| Type | Meaning |
|---|---|
| `boolean` | booleans |
| `string` | strings |
| `binary` | binary data |
| `int8`, `int16`, `int32`, `int64` | signed integers |
| `uint8`, `uint16`, `uint32`, `uint64` | unsigned integers |
| `bigint` | arbitrary-precision integer |
| `float32`, `float64` | floating point |
| `decimal` | arbitrary-precision decimal |
| `unit` | the unit type (one value) |
| `void` | the uninhabited (bottom) type |

## 3. Compound types

| Type | Meaning |
|---|---|
| `list<string>` | a list of strings |
| `set<int32>` | a set of int32 |
| `map<string, int32>` | a map from strings to int32 |
| `optional<int32>` | zero or one int32 |
| `(int32, string)` | a pair (binary product) |
| `either<string, int32>` | a binary sum (left string, or right int32) |
| `int32 → string` | a function type (right-associative: `a → b → c` = `a → (b → c)`) |
| `effect<int32>` | an effectful computation producing an int32 |
| `example.Person` | a reference to a named type |
| `list<example.Person>` | types compose freely |

## 4. Records, unions, wrappers, and polymorphism

**Record** — a product of named fields:

```
Person := record{
  firstName: string,
  lastName: string,
  age: int32,
  nicknames: list<string>}
```

**Union** — a sum of named variants (each with a type; use `unit` for a variant carrying no data):

```
Color := union{
  red: unit,
  green: unit,
  blue: unit,
  custom: string}
```

**Wrapper** (newtype) — a distinct named type around one underlying type:

```
Meters := wrap{int32}
```

**Polymorphic types** — `forall` (`∀`) binds type variables; `⇒` adds class constraints:

```
Pair := forall a, b. (a, b)

Sorter := forall t. (ordering t) ⇒ list<t> → list<t>
```

A polymorphic type is **applied** with the same angle brackets used by the
built-in parameterized types, supplying one argument per bound variable:

```
Quantity := forall v, u. record{value: v, unit: u}

Length := Quantity<decimal, LengthUnit>
```

`list<string>` and `map<string, int32>` are the same construct; the built-in
parameterized types are not special-cased in the syntax.

## 5. Modules

Definitions live in **modules**. A module is an organizational unit with a
namespace, a collection of definitions, and dependencies on other modules
(see [Concepts](Concepts)). In the textual syntax, a file declares its namespace
with `module`, then names the modules it depends on with `import`:

```
module com.example.geometry.shapes

import com.example.geometry.units as units

Circle := record{
  center: Point,
  radius: units.Meters}

Point := record{x: units.Meters, y: units.Meters}
```

The namespace is a dotted name, conventionally reverse-DNS. Definitions in the
module are written unqualified; `Circle` above defines
`com.example.geometry.shapes.Circle`.

`import ... as` binds a local alias for the namespace, which is how
`units.Meters` above refers to `com.example.geometry.units.Meters`. The alias is
local to the file: another module may bind `units` to a different namespace.

Because bare dotted names are read greedily as qualified names (§2.4), the fully
qualified name is unambiguous on its own and remains available whether or not an
alias is bound. The alias exists to keep references short.

---

# Part II — Terms (values)

Terms are values. Nominal terms (records, injections, etc.) **carry the name of their type**.

## 6. Literals

| Example | Meaning |
|---|---|
| `true`, `false` | booleans |
| `42:int32`, `-7:int64` | integers — **mandatory width suffix** |
| `0.42:float32`, `2.5e10:float64` | floats — **mandatory precision suffix** |
| `NaN:float64`, `Infinity:float32`, `-Infinity:float64`, `-0.0` | float special values |
| `3.14`, `-0.5`, `1.2e9`, `6.02e-23` | decimals — a bare number, **no suffix** |
| `1.10` vs `1.1` | distinct decimals: scale is significant (trailing zeros preserved) |
| `"hello"` | string |
| `"aGVsbG8=":binary` | binary — base64 string with the `binary` suffix |

An unsuffixed number is always a `decimal`; integers and floats always carry their `:width` suffix.

## 7. Collections

| Example | Type | Meaning |
|---|---|---|
| `[1:int32, 2:int32, 3:int32]` | `list<int32>` | list — square brackets |
| `[]` | | the empty list |
| `{1:int32, 2:int32}` | `set<int32>` | set — braces, no `=` in elements |
| `{}` | | the empty set |
| `{"a" = 1:int32, "b" = 2:int32}` | `map<string, int32>` | map — braces, `key = value` |
| `{=}` | | the empty map (distinct from the empty set `{}`) |
| `given("hi")` | `optional<string>` | a present optional |
| `none` | `optional<t>` | an absent optional |

## 8. Products and sums

| Example | Type | Meaning |
|---|---|---|
| `(1:int32, "x")` | `(int32, string)` | pair |
| `left(1:int32)` | `either<int32, t>` | either — left case |
| `right("x")` | `either<t, string>` | either — right case |
| `unit` | `unit` | the unit value |

## 9. Nominal terms: records, unions, wrappers

Construct a **record** with `record(TypeName){field = term, …}`; project a field with
`project(TypeName){field}`:

```
record(example.Person){firstName = "Alice", lastName = "Smith", age = 30:int32}

project(example.Person){firstName}          # a function: Person → string
```

Inject a **union** variant with `inject(TypeName){variant = term}`; eliminate with
`case(TypeName){ variant = handler, … }` (an optional default is the wildcard field `_`, written last):

```
inject(example.Color){red = unit}

case(example.Color){
  red = "stop",
  green = "go",
  _ = "caution"}
```

Wrap/unwrap a **wrapper**:

```
wrap(example.Meters){100:int32}

unwrap(example.Meters)                       # a function: Meters → int32
```

## 10. Functions, application, and local bindings

| Example | Meaning |
|---|---|
| `λx. x` | identity lambda |
| `λx:int32. add x 1:int32` | lambda with an explicit domain type |
| `add 1:int32 2:int32` | application — adjacency, left-associative |
| `f (g x)` | parenthesize to group a nested application |
| `Λt. λx:t. x` | type-lambda: bind type variable `t`, then the value lambda |
| `f⟨int32⟩` | type application — supply a type argument (postfix) |

Local bindings with `let` (mutually recursive; `:=` binds, `in` precedes the body):

```
let x := 1:int32,
    y := add x 2:int32
  in mul x y
```

## 11. Annotations

An annotation attaches a metadata map to a term with postfix `@`:

```
x @{description = "the input value"}

f x @(compute meta)                          -- parenthesize a larger payload
```

Annotations are transparent to meaning (they do not change a term's type, reduction, or equality) and
round-trip through the syntax.

---

## A worked example

A type definition and a value inhabiting it:

```
# type
Person := record{firstName: string, lastName: string, age: int32}

# a value
record(example.Person){firstName = "Alice", lastName = "Smith", age = 30:int32}
```

A small polymorphic function (pairs are taken apart with the `hydra.core.lib.pairs` primitives `first` and
`second`, applied as ordinary functions):

```
let swap := λp. (hydra.core.lib.pairs.second p, hydra.core.lib.pairs.first p)
  in swap (1:int32, "x")
```

---

For the authoritative rules — operator precedence, name escaping (backticks), canonical spacing and
ordering, reserved words, and the full grammar — see the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).
For the underlying data model (what terms and types *are*), see the
[data model specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/data-model.md)
and the [Concepts](Concepts) page.
