# Textual syntax by example

This page teaches Hydra's **native textual syntax** — the notation Hydra uses to print and parse terms
and types — by example. It is a learning and quick-reference companion; for the exhaustive, normative
grammar (precedence, escaping, canonical form), see the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).

The notation is produced by the `hydra.core.print.*` functions and read back by the `hydra.core.parse.*`
functions (#497, #711) — a round-tripping reader/writer pair for types, type schemes, term signatures,
terms, and modules (type, term, and primitive definitions). Most people start by writing **type
definitions**, so types come first (§§1–7), then **terms** — values (§§8–13).

> Note: the syntax is still stabilizing. The operator/pipeline sugar (§14), destructuring sugar (§15),
> and `do`-block sugar (§16) are parse-only — the parser accepts them but the printer never emits them,
> so round-tripping through those sugared spellings is not a goal. Everything else on this page is
> both printed and parsed.

---

# Part I — Types

## 1. Defining a type

A type definition is introduced with `type` and `=`:

```
type Person = record{firstName: string, lastName: string, age: int32}
```

`Person` is the name being defined; the right-hand side is the type. The rest of this section shows
what can appear on the right-hand side.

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
| `list string` | a list of strings |
| `set int32` | a set of int32 |
| `map string int32` | a map from strings to int32 |
| `optional int32` | zero or one int32 |
| `(int32, string)` | a pair (binary product) |
| `either string int32` | a binary sum (left string, or right int32) |
| `int32 → string` | a function type (right-associative: `a → b → c` = `a → (b → c)`) |
| `effect int32` | an effectful computation producing an int32 |
| `example.Person` | a reference to a named type |
| `map string (list example.Person)` | types compose freely; a compound argument is parenthesized |

The built-in type constructors apply by juxtaposition, like any other type application (§4).
The older angle-bracket spellings (`list<string>`, `map<string, int32>`, …) are still accepted on input,
but the printer writes juxtaposition.

## 4. Records, unions, wrappers, and polymorphism

Each field, variant, or definition may carry its own `##` doc comment, written on the line(s) directly
above it:

**Record** — a product of named fields, one per line, each with its own optional `##` comment:

```
## A person's basic contact details
type Person = record{
  firstName: string,
  lastName: string,
  age: int32,
  nicknames: list string}
```

**Union** — a sum of named variants (each with a type; use `unit` for a variant carrying no data):

```
type Color = union{
  red: unit,
  green: unit,
  blue: unit,
  custom: string}
```

**Wrapper** (newtype) — a distinct named type around one underlying type, written with the
`wrap` keyword applied to that type:

```
type Meters = wrap int32
```

`wrap(int32)` is the same type and is still accepted on input.

**Polymorphic types** — declare a type's bound variables as parameters after its name:

```
type Pair a b = (a, b)
```

Declared parameters are shorthand for a leading quantifier, so `type Pair = forall a, b. (a, b)` and
`type Pair = ∀a, b. (a, b)` define exactly the same type. The printer writes declared parameters.

The chained spelling `forall a. forall b. T` is the same type and is also accepted on input — the
printer always collapses a directly nested `forall` chain back into one multi-binder head.

(In a signature, the quantifier opens a **type scheme** header, which the printer writes with `∀`: the header of a
`primitive` or `term` signature. Both write their header before an arrow chain, e.g.
`∀x.boolean → lazy x → lazy x → x`; a `primitive` may name a parameter by parenthesizing it, e.g.
`∀x. (p: boolean) → (t: lazy x) → (f: lazy x) → x` (§6, §7). A multi-binder `∀`
header spells its variables `∀x, y.` (a space after each comma, same convention as `forall`/`λ`/`Λ`),
e.g. `∀k, v.lazy v → k → Map k v → v`. The `∀` header is itself omitted when a signature
has no type variables at all — `add : int32 → int32 → int32`, not `add : ∀.int32 → int32 → int32`.
Type-class constraints follow the signature as a `where` clause: `∀x. (x: x) → (y: x) → boolean where equality x`.
The older `(equality x) ⇒` header form is still accepted on input.)

A user-defined polymorphic type is **applied by adjacency**, the same way a function is applied to
its arguments — one type argument per bound variable, side by side, no brackets:

```
type Quantity = forall v, u. record{value: v, unit: u}

type Length = Quantity decimal LengthUnit
```

The built-in parameterized types (`list`, `set`, `map`, `optional`, `either`, `effect`, `wrap`) are applied
the same way: `list int32`, `map string (list int32)`.

## 5. Modules

Definitions live in **modules**. A module is an organizational unit with a
namespace, a collection of definitions, and dependencies on other modules
(see [Concepts](Concepts)). In the textual syntax, a file declares its namespace
with `module`, then names the modules it depends on with `import`:

```
module com.example.geometry.shapes

import com.example.geometry.units as units

type Circle = record{
  center: Point,
  radius: units.Meters}

type Point = record{x: units.Meters, y: units.Meters}
```

The namespace is a dotted name, conventionally reverse-DNS.
A printed module opens with the comment line `# hydra-syntax: 2`, naming the syntax version the file is
written in; it is an ordinary `#` comment, so a file without it parses the same. Definitions in the
module are written unqualified; `Circle` above defines
`com.example.geometry.shapes.Circle`.

The printer writes every cross-module reference unqualified wherever that is unambiguous, so the
printed form of the module above refers to `Meters` rather than `units.Meters` if no other import
would also declare a local `Meters`. Every dependency still gets its own `import` line regardless of
whether the module's body ends up referring to it bare or qualified — `import` declares the
dependency, qualification is a separate, per-reference decision. An `as` alias is added only when
two imports would otherwise collide on the same local name; an unambiguous import can be written
without one.

When you write a reference yourself, use the name bare (`cos`), fully qualified
(`hydra.core.lib.math.cos`), or qualified by the import's alias. A shortened prefix is not an alias:

```
import hydra.core.lib.math as math     # 'math.cos' now resolves to hydra.core.lib.math.cos

import hydra.core.lib.math             # here 'math.cos' does NOT resolve; write 'cos'
                                       # or 'hydra.core.lib.math.cos'
```

Because bare dotted names are read greedily as qualified names (§2.4), a fully qualified reference
is always unambiguous on its own and remains available whether or not an alias is bound — the alias
exists to disambiguate a genuine collision, not merely to shorten a reference that was already safe
to print bare.

A module's `.hydra` file sits at the path spelled by its namespace, with dots as directories: the
Hydra kernel's own `hydra.core.lib.regex` module lives at
`packages/hydra-kernel/src/main/hydra/hydra/core/lib/regex.hydra`.

## 6. Doc comments

A `##` line (two hashes — distinct from an ordinary `#` comment, which is pure throwaway
whitespace) immediately above a module header, a type/term/primitive definition, or a record/union
field is a **doc comment**: it round-trips as structured metadata, not as discarded commentary.
The simple case is a plain description:

```
## A person's basic contact details
type Person = record{
  ## Given name
  firstName: string,
  lastName: string,
  age: int32}
```

A blank `##` line separates the description from further prose comments, and from a trailing block
of `@tag` lines — `@seeAlso`, `@availableSince`/`@deprecatedSince`, and `@requirement`/
`@recommendation` (named provisions):

```
## Validate that a person's age is non-negative.
##
## Returns an error message if the age is negative, or none if the person is valid.
##
## @availableSince 0.18
## @requirement nonNegativeAge: validatePerson returns none for every person whose age is >= 0.
term validatePerson = λp. ...
```

(`term name [: signature] = body` defines a term binding — its own `: signature` is written only
when present, since the printer omits it and relies on inference otherwise, which is what every
kernel `.hydra` term definition does. That signature is a *term signature* — a `∀` header,
optionally with `lazy` parameters (§7) — not a plain `type` scheme, so that syntax belongs there
and never in a `type` definition's own `=`. A term's description is a leading `##` line too,
exactly as for a type — there is no trailing `@{description=…}` on a printed definition body.)

A `primitive name : signature` — with no `= body` — declares a
host-implemented primitive, optionally followed by `= body` to also give a default implementation
other hosts fall back to. Unlike a term's signature, a primitive's signature is always present (never
omitted/inferred), and it may name each parameter by writing it in parentheses, `(name: type)`.
Parameter and result descriptions move into the doc comment as `@param <name>: <description>` and
`@return <description>` lines, rather than living in the signature itself:

```
## Test whether a character is alphabetic.
## @param char: the character to test, as a Unicode code point
## @return true if the character is alphabetic
primitive isAlpha : (char: int32) → boolean
```

A polymorphic primitive writes its `∀` header first, for example
`primitive ifElse : ∀x. (p: boolean) → (t: lazy x) → (f: lazy x) → x` (§7).
A primitive with no parameters is just its result type:

```
primitive pi : float64
```

The older parameter-list form, `primitive isAlpha (char: int32) : boolean`, is still accepted on input.

Field-level doc comments are the exception to "`##` comments are structured metadata": a field has
no separate metadata slot of its own, so only its `description` is supported (one `##` line,
directly above the field) — the richer `@tag` forms above (including `@param`/`@return`) are
definition- and module-level only.

## 7. Lazy parameters

A `term` signature parameter, or a `primitive`'s named parameter, may be marked `lazy`, meaning
the host passes that argument thunked rather than evaluated eagerly — used for short-circuiting
primitives like `optionals.match` or `ifElse`:

```
## Compute a conditional expression.
## @param p: the boolean condition
## @param t: the value returned when p is true
## @param f: the value returned when p is false
## @return t if p is true, or f if p is false
primitive ifElse : ∀x. (p: boolean) → (t: lazy x) → (f: lazy x) → x
```

---

# Part II — Terms (values)

Terms are values. Nominal terms (records, injections, etc.) **carry the name of their type**.

## 8. Literals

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

## 9. Collections

| Example | Type | Meaning |
|---|---|---|
| `[1:int32, 2:int32, 3:int32]` | `list int32` | list — square brackets |
| `[]` | | the empty list |
| `set{1:int32, 2:int32}` | `set int32` | set — `set` before braces |
| `set{}` | | the empty set |
| `map{"a" = 1:int32, "b" = 2:int32}` | `map string int32` | map — `map` before braces, `key = value` |
| `map{}` | | the empty map |
| `given "hi"` | `optional string` | a present optional |
| `none` | `optional t` | an absent optional |

The head word decides whether braces hold a set or a map.
The headless spellings are still accepted on input: `{1:int32, 2:int32}` is a set, braces whose entries
contain `=` are a map, `{}` is the empty set and `{=}` the empty map.
`given`, like `left` and `right` (§10), applies by juxtaposition, so a compound argument is parenthesized
(`given (f x)`); `given("hi")` is the same term.

## 10. Products and sums

| Example | Type | Meaning |
|---|---|---|
| `(1:int32, "x")` | `(int32, string)` | pair |
| `left 1:int32` | `either int32 t` | either — left case |
| `right "x"` | `either t string` | either — right case |
| `unit` | `unit` | the unit value |

## 11. Nominal terms: records, unions, wrappers

Nominal construction and elimination have an abbreviated **sugar** form (#809): a type name written
immediately before `{…}` (construction) or `[…]` (elimination), with no space between the name and
the bracket. The sugar is the canonical printed form. The keyword forms
(`record(…)`/`inject(…)`/`wrap(…)`/`project(…)`/`unwrap(…)`) remain valid everywhere — the sugar is
additive.

Construct a **record** by prefixing the fields with the type name; project a field with `TypeName/field`:

```
example.Person{firstName = "Alice", lastName = "Smith", age = 30:int32}

example.Person/firstName                     # a function: Person → string
```

Every token of the path abuts, and the type name must be capitalized, so `a/b` stays division.
The bracket form `example.Person[firstName]` means the same; the printer falls back to it when the type's
local name is not capitalized.

A unit-valued field may be written bareword — `contactInfo` is shorthand for `contactInfo = unit`:

```
example.Person{contactInfo, firstName = "Arthur"}
```

Inject a **union** variant the same way — a single field over a union type. The reader tells an
injection from a one-field record by the type's own definition (the schema), so `Color{red}` is an
injection because `Color` is a union, while `Person{contactInfo}` is a one-field record. Eliminate a
union with `cases(TypeName){ variant = handler, … }` (an optional default is the wildcard field
`` `_` ``, written last and always backticked — `_` is a reserved word):

```
example.Color{red}                           # unit-valued variant (bareword)
example.Length{meters = 1.0:float64}         # variant carrying data

cases(example.Color){
  red = "stop",
  green = "go",
  `_` = "caution"}
```

`cases(TypeName){ … }` is the matcher as a *function*. To match a value directly, use the **applied
`case`** form — `case TypeName scrutinee { variant [binder] = body, …, `_` = default }` — which
desugars to that matcher applied to the scrutinee. A branch may bind the variant's payload: `meters m
= …` gives the handler `λm. …`, while a payload-free branch (`red = …`) keeps its body as the handler
as-is. The scrutinee is parsed tightly, so a compound scrutinee is parenthesized (`case T (f x) {…}`):

```
case example.Length len {
  meters m = m,                              # binds the payload: handler is λm. m
  feet f = multiply f 0.3048:float64,
  `_` = 0.0:float64}
```

This sugar is parse-only: there is no distinct term for it, so the printer renders it back as the
desugared `cases(TypeName){…} scrutinee` application, not the `case` spelling.

Construct a **wrapper** by prefixing the wrapped term with the type name; unwrap with `TypeName/`
(a trailing slash):

```
example.Meters{100:int32}

example.Meters/                              # a function: Meters → int32
```

Applied to an argument, the slash needs a space after it, `example.Meters/ x`, since `example.Meters/x`
projects a field `x`.
`example.Meters[]` (empty brackets) also unwraps; as for projection, the printer uses it when the type's local
name is not capitalized.

The keyword forms still parse, and are what you fall back to in the rare ambiguous cases — e.g. a
wrapper around a bare *variable* (`wrap(example.Meters){x}`), since `example.Meters{x}` reads as a
one-field record, not a wrapped variable.

## 12. Functions, application, and local bindings

| Example | Meaning |
|---|---|
| `λx.x` | identity lambda |
| `λx:int32.add x 1:int32` | lambda with an explicit domain type |
| `λa, b.add a b` | multi-parameter lambda — sugar for `λa.λb.add a b`; the printer collapses a nested-lambda chain into one binder head |
| `add 1:int32 2:int32` | application — adjacency, left-associative |
| `f (g x)` | parenthesize to group a nested application |
| `Λt.λx:t.x` | type-lambda: bind type variable `t`, then the value lambda |
| `Λa, b.t` | multi-binder type-lambda — sugar for `Λa.Λb.t` |
| `f⟨int32⟩` | type application — supply a type argument (postfix) |

A space after the dot is accepted on input, but the printer always writes `λx.body` — no space
before the body. A comma inside a binder's own domain type belongs to that type, not the
binder-list separator: with the older angle-bracket spelling, `λx:map<k, v>, y.body` binds two parameters,
`x` (of type `map k v`) and `y`.

Local bindings with `let` (mutually recursive; `:=` binds, `in` precedes the body):

```
let x := 1:int32,
    y := add x 2:int32
  in mul x y
```

Line breaks and indentation are whitespace, not grammar — the printer breaks a long `let` across
lines (one binding per line, `in body` on its own line too) only when the whole expression does not
fit on one line; a short `let` like the one above prints on one line. Where the breaks fall is not
significant to parsing.

## 13. Annotations

An annotation attaches a metadata map to a term with postfix `@`, which abuts the term to its left
(no space):

```
x@{description = "the input value"}

f x@(compute meta)                           # parenthesize a larger payload
```

Annotations are transparent to meaning (they do not change a term's type, reduction, or equality) and
round-trip through the syntax.
The annotation map is written without the `map` head that a map value carries (§9).
Types are annotated the same way.
An annotated argument of a keyword constructor is parenthesized, `wrap ((list string)@{minLength = 1:int32})`,
because a `@{…}` after a parenthesized keyword argument annotates the whole application.

On a `type`/`term`/`primitive` definition, a `description` annotation is written as a leading `##`
doc comment (§6) instead of a trailing `@{description = …}` suffix; a non-description annotation key
on a term (e.g. `@{availableSince = "0.17.6"}`) still prints as a trailing suffix.

## 14. Operators and pipelines

*Sugar from [issue #811](https://github.com/CategoricalData/hydra/issues/811). This sugar is
parse-only: the parser desugars it immediately to the existing prefix-application form shown on the
right below, but the printer does not emit it, so round-tripping through the sugared spelling is not a
goal (`parse(print(parse(s))) ≠ s` in general for operator-sugared input).*

| Sugar | Desugars to |
|---|---|
| `x + y` | `math.add x y` |
| `x - y` | `math.sub x y` (binary minus) |
| `x * y` | `math.mul x y` |
| `x / y` | `math.divide x y` |
| `x < y`, `x <= y`, `x >= y`, `x > y` | `ordering.lt`/`lte`/`gte`/`gt x y` |
| `x == y` | `equality.equal x y` |
| `x && y`, `x \|\| y`, `!x` | `logic.and`/`logic.or x y`, `logic.not x` |
| `x \|> f \|> g` | `g (f x)` — left-to-right pipeline chaining |

Precedence, tightest to loosest: `!` (prefix), then `*` `/`, then `+` `-`, then the comparisons, then
`&&`, then `\|\|`, then `\|>` — all looser than application and tighter than `→`, so `f x + g y` parses
as `(f x) + (g y)`. `*` `/` `+` `-` and `\|>` are left-associative; `&&` and `\|\|` are right-associative
(matching `logic.and`/`or`'s short-circuit nesting). `&&` and `\|\|` inherit short-circuit evaluation
for free: `logic.and`/`or` are lazy in their second operand, so the plain desugared application is
already short-circuiting. `!x` also accepts the Unicode spelling `¬x`. A leading `-` abutting digits
(`-1:int32`) is a negative literal, not a subtraction; binary `-` is recognized only at an operator
boundary (with surrounding space), so `f -1:int32` is application, while `a - b` is subtraction.

A string/list concatenation operator (candidate `++`) is **not** included: it maps to two primitives
(`strings.concat2` vs. `lists.concat2`) and needs a monoid-like typeclass to resolve by operand type —
tracked as a follow-up. Dropping the mandatory `:int32`/`:float64` literal-width suffix (e.g.
`42:int32` → `42`) is likewise excluded — it needs numeric-typeclass-driven literal defaulting in the
type checker, not parser sugar.

## 15. Pattern matching and destructuring

*Sugar from [issue #811](https://github.com/CategoricalData/hydra/issues/811). Same parse-only caveat
as section 14: these forms desugar immediately to the existing `let`/`λ` shapes shown, with no new AST
node, so the printer does not reconstruct the sugared form.*

Two pattern forms are supported: a **pair** pattern `(x, y)`, and a **typed record** pattern
`TypeName{field1, field2, …}`. A record pattern requires the record's type name (just as nominal
construction `Person{…}` and projection `Person[field]` do in section 11): the explicit name lets the
parser build each field projection at parse time, with no type inference.

Destructuring in a `let` binding:

```
let (x, y) := somePair in mul x y
  # → let p := somePair, x := pairs.first p, y := pairs.second p in mul x y

let Person{firstName, lastName} := somePerson in concat2 firstName lastName
  # → let p := somePerson, firstName := Person[firstName] p, lastName := Person[lastName] p in ...
```

Destructuring a lambda parameter — sugar for a lambda over one argument, immediately destructured:

```
λ(x, y).mul x y                         # sugar for: λp. let (x, y) := p in mul x y
λPerson{firstName, lastName}.…          # sugar for: λp. let Person{firstName, lastName} := p in …
```

The **untyped** record pattern `let {firstName, lastName} := e` (no type name) is not supported: the
context-free parser cannot resolve the scrutinee's record type to pick each projection's type name; it
needs a type-aware pass and is tracked as a follow-up. Extending `case` to match nested shapes directly
(not just the top-level variant tag) is likewise noted as in-scope but still open — it needs the same
type-aware layer.

## 16. Monadic `do` blocks

*Sugar from [issue #811](https://github.com/CategoricalData/hydra/issues/811) — the primary motivation
behind the issue's other sugar. Like the rest of this section it is parse-only: the block desugars
purely syntactically, driven by the monad tag, to nested calls on the named monad's `bind` primitive.*

A `do` block names its monad with a leading tag (`either`, `list`, `optional`, or `effect` — the four
kernel types with a uniform `bind : m x → (x → m y) → m y`; `map` is excluded, since `map k v` has
no lawful uniform `bind`). Clauses are comma-separated; braces delimit the block; a clause is either a
bind (`name := term`) or the final result term:

```
do either {
  x := readFile path,
  y := decodeUtf8 x,
  eithers.right y
}
```

This desugars to:

```
eithers.bind (readFile path) (λx. eithers.bind (decodeUtf8 x) (λy. eithers.right y))
```

The monad tag is required because the parser is context-free and desugars immediately — it cannot
infer which `bind` to emit from operand types. An **untagged** `do`, resolved by a `Monad` typeclass at
inference time, is the eventual goal but is a type-checker feature, not parser sugar, and is tracked
as a separate follow-up.

---

## Source spans

When a term is parsed with `parseTermWithSpans`, each node is wrapped in a span-only annotation (reserved key
`sourceSpan`) recording the half-open range of codepoint offsets it was parsed from.
Spans are surface trivia, like comments: `parseTerm` strips them, so `parse . print = id` is unaffected.
`hydra.core.positions` provides `spanAtPath` (resolve a subterm path to its span) and `offsetToPosition`
(convert an offset to a zero-based line and column).
See `HYDRA-SYN-SOURCE-SPANS` in the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).

## Parsing your own modules

To read several `.hydra` files into modules, call `hydra.core.parse.packaging.parseModules(depModules, sources)`,
which takes the modules your files depend on and one `(path, text)` pair per file.
It resolves references between your own files as well as into the dependencies, and reports errors as
`path: line:col: message`.
See the
[downstream code generation recipe](https://github.com/CategoricalData/hydra/blob/main/docs/recipes/downstream-codegen.md)
for a complete example.

## Editor support

The repository's `editors/vscode` directory contains a VS Code extension with syntax highlighting for `.hydra` files.
It is not yet published.

## A worked example

A type definition and a value inhabiting it:

```
# type
type Person = record{firstName: string, lastName: string, age: int32}

# a value
Person{firstName = "Alice", lastName = "Smith", age = 30:int32}
```

A small polymorphic function (pairs are taken apart with the `hydra.core.lib.pairs` primitives
`first` and `second`, applied as ordinary functions; printed unqualified when no other import
declares them, otherwise qualified with the module's alias, e.g. `pairs.first`):

```
let swap := λp.(pairs.second p, pairs.first p)
  in swap (1:int32, "x")
```

---

For the authoritative rules — operator precedence, name escaping (backticks), canonical spacing and
ordering, reserved words, and the full grammar — see the
[syntax specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/syntax.md).
For the underlying data model (what terms and types *are*), see the
[data model specification](https://github.com/CategoricalData/hydra/blob/main/docs/specification/data-model.md)
and the [Concepts](Concepts) page.
