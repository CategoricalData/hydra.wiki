# Effects in Hydra

The core of Hydra is a purely functional language: no global state, no side effects.
This allows us to make formal guarantees about the behavior of Hydra programs,
regardless of which programming environment they are evaluated in.
However, a programming language which cannot interact with the operating system and
the file system would be severely limited. In order to interface with the outside
world, Hydra also provides *effectful* features which are kept strictly separate
from the pure features: effectful programs can include pure programs, but not the reverse.

Hydra's `effect<t>` type constructor represents an effectful computation which,
when interpreted by a host application, may perform host interactions and produce
a value of type `t`.

The `effect` constructor makes host interaction visible in the type of a term.
This lets Hydra distinguish pure terms from terms which describe effects.

## Motivation

### Effects and translingual consistency

Before effects, Hydra applications had to re-implement the same I/O logic in each host: the code-generation
utilities in Haskell, Java, and Python, for example, all did essentially the same thing using
language-specific file and process facilities.
That duplicates effort and forces us to trust, without a guarantee, that each host's wrappers behave
identically — antithetical to Hydra's core objective of writing logic once and propagating it to every
target with equivalent semantics.
Effects extend that guarantee to I/O: the logic is written once in Hydra, each host supplies native
implementations of the effectful primitives, and the hydra-kernel test suite validates that they agree.

### Why effects must be explicit

Hydra is built around pure, typed terms.
Hidden impure primitives such as:

```hydra
readFile : string -> string
```

would not be consistent with that design.
The type says the function is pure, even though evaluating it depends on external
state and may fail for reasons outside Hydra's data model.

Effectful operations instead return `effect<t>`:

```hydra
readFile : FilePath -> effect<either<FileError, binary>>
writeFile : FilePath -> binary -> effect<either<FileError, unit>>
```

The effect is explicit.
Code which consumes the result must sequence the effect rather than treating it
as an ordinary pure value.
Recoverable failures are explicit in the result type, just as they are in pure
Hydra code.

## The effect type constructor

`effect<t>` is a core `Type` grammar constructor, analogous to `optional<t>`,
`either<l, r>`, and `list<t>`.

Examples:

```hydra
effect<string>
effect<unit>
effect<boolean>
effect<list<string>>
```

The constructor is `effect<t>`, part of the type grammar, rather than a named type
such as `Effect<t>` defined in a model module.
This follows the same precedent that replaced Hydra's old named `Flow` monad with the
core `either<l, r>`: an abstraction foundational enough to appear throughout the kernel
and in primitive signatures is best represented as a core type constructor.
For the general convention on when to prefer a core constructor over a named type in
primitive signatures, see
[Adding primitives § Prefer core type constructors](https://github.com/CategoricalData/hydra/blob/main/docs/recipes/adding-primitives.md#prefer-core-type-constructors-in-signatures).

## Standard combinators

The `hydra.core.lib.effects` module provides the standard combinators for working with
effects.
It is analogous to modules such as `hydra.core.lib.optionals` and `hydra.core.lib.eithers`.

The primitive set is:

```hydra
pure : a -> effect<a>

map : (a -> b) -> effect<a> -> effect<b>

bind : effect<a> -> (a -> effect<b>) -> effect<b>

apply : effect<(a -> b)> -> effect<a> -> effect<b>

compose : (a -> effect<b>) -> (b -> effect<c>) -> a -> effect<c>

foldl : (a -> b -> effect<a>) -> a -> list<b> -> effect<a>

mapList : (a -> effect<b>) -> list<a> -> effect<list<b>>

mapOptional : (a -> effect<b>) -> optional<a> -> effect<optional<b>>
```

`pure` lifts a pure value into an effect.
`map` transforms the result of an effect.
`bind` sequences effects, passing the first result to a function which produces
the next effect.
The other combinators follow patterns already used by libraries such as
`hydra.core.lib.optionals`, `hydra.core.lib.eithers`, and `hydra.core.lib.lists`.
`foldl` and `mapList` sequence list elements from left to right.
There is no `fail` primitive in this model.

## Failure

`effect<t>` does not have a separate Hydra-level failure channel.
By default, effects are not allowed to fail as Hydra values.
An effect is allowed to produce a failure value only when its result type says so.

For example, a file read which may report a structured file error should have a
type such as:

```hydra
readFile : FilePath -> effect<either<FileError, binary>>
```

Then the effect itself produces an `either<FileError, binary>`.
The `left` case is an ordinary Hydra value, not a hidden host exception.

This avoids having two incompatible error mechanisms, such as an unstructured
`string`-based `fail` in `hydra.core.lib.effects` plus structured `either<e, t>`
results in domain-specific libraries.

Host interpretation can still fail catastrophically or operationally, for example
because a host implementation is missing or an external system crashes.
Those are host/application failures at the execution boundary, not Hydra values
constructed by `effect<t>`.

## Domain-specific effect libraries

Domain libraries expose effectful operations by returning `effect<t>`.
The first such library is `hydra.core.lib.files`, which provides file-system operations:

```hydra
appendFile      : FilePath -> binary -> effect<either<FileError, unit>>
copy            : boolean -> FilePath -> FilePath -> effect<either<FileError, unit>>
createDirectory : boolean -> FilePath -> effect<either<FileError, unit>>
exists          : FilePath -> effect<either<FileError, boolean>>
listDirectory   : FilePath -> effect<either<FileError, list<FilePath>>>
readFile        : FilePath -> effect<either<FileError, binary>>
removeDirectory : boolean -> FilePath -> effect<either<FileError, unit>>
removeFile      : FilePath -> effect<either<FileError, unit>>
rename          : FilePath -> FilePath -> effect<either<FileError, unit>>
status          : FilePath -> effect<either<FileError, FileStatus>>
writeFile       : FilePath -> binary -> effect<either<FileError, unit>>
```

The `boolean` argument to `copy`, `createDirectory`, and `removeDirectory` selects
recursive behavior.
File contents are `binary` (not `string`): reads and writes move raw bytes, so the
host moves the data without imposing a text encoding.
To work with text, decode/encode explicitly with `hydra.core.lib.text` (see below).

The second such library is `hydra.core.lib.system`, Hydra's "System Interfaces" library —
process execution, the environment, and the clock (the capabilities of the POSIX XSH
volume, which holds `system()`/`getenv` and `clock_gettime` alike):

```hydra
execute                : Command -> effect<either<SystemError, ProcessResult>>
exit                   : StatusCode -> effect<unit>
getEnvironment         : effect<map<EnvironmentVariable, string>>
getEnvironmentVariable : EnvironmentVariable -> effect<optional<string>>
getTime                : effect<Timespec>
getWorkingDirectory    : effect<either<SystemError, FilePath>>
readStdin              : effect<either<SystemError, binary>>
writeStderr            : binary -> effect<either<SystemError, unit>>
writeStdout            : binary -> effect<either<SystemError, unit>>
```

`execute` runs a program directly (no shell), capturing stdout and stderr as `binary`
and the exit code; `Command` carries the program, arguments, and an optional working
directory and replacement environment. Like `hydra.core.lib.files`, it uses a small
POSIX-based vocabulary (`hydra.core.system`, `hydra.core.error.system`) so signatures stay
self-describing.

`readStdin`, `writeStdout`, and `writeStderr` give a Hydra program its own standard
streams — distinct from `execute`, which captures a *child* process's streams. They
work in raw `binary` (POSIX file descriptors 0/1/2), so a program that produces or
consumes text decodes/encodes explicitly with `hydra.core.lib.text`. This closes the gap
that otherwise left a Hydra program mute: any orchestrator, CLI tool, or progress
reporter needs to read stdin and write stdout/stderr directly.

Other effectful libraries may cover randomness, networking, databases, or
application-specific host capabilities.

### Supporting types: `hydra.core.file`, `hydra.core.system`, and `hydra.core.time`

`hydra.core.lib.files` and `hydra.core.lib.system` are built on small POSIX-based type
vocabularies (`hydra.core.file`, `hydra.core.system`, and the shared `hydra.core.time`), so
signatures stay self-describing rather than using bare strings and integers:

- **`FilePath`** — a host file-system path (a POSIX *pathname*, XBD §3.254),
  modeled as a `wrap` of `string`.
- **`FileType`** — an enumeration of POSIX file types from `<sys/stat.h>`
  (`block`, `character`, `directory`, `fifo`, `regular`, `link`, `socket`).
- **`FileStatus`** — the subset of POSIX `struct stat` Hydra exposes:
  `fileType`, `size` (bytes), `modificationTime`, and the optional `accessTime`
  and `statusChangeTime`.
- **`Command`** / **`ProcessResult`** (in `hydra.core.system`) — the inputs and outputs
  of `execute`: a program plus arguments, optional working directory and environment;
  and the captured `exitCode` (a **`StatusCode`**), `stdout`, and `stderr` (`binary`).
- **`EnvironmentVariable`** — an environment-variable *name* (a `wrap` of `string`).
- **`Timespec`** (in `hydra.core.time`) — the POSIX `struct timespec`: `seconds`
  (`int64`, signed, since the Unix Epoch) and `nanoseconds` (`uint32`, in
  `[0, 999999999]`). Both file timestamps and `getTime` use this type.

`FileError` and `SystemError` (in `hydra.core.error.file` / `hydra.core.error.system`) are the
structured error types returned in the `left` branch of file and system results — e.g.
not-found / already-exists / permission-denied / invalid-path for files, and
command-not-found / permission-denied / invalid-working-directory / interrupted / other
for system calls.

### Text codecs: `hydra.core.lib.text`

Because file contents are `binary`, `hydra.core.lib.text` provides the bridge to and
from text:

```hydra
decodeUtf8 : binary -> either<string, string>
encodeUtf8 : string -> binary
```

`decodeUtf8` returns `left` with a host-provided message when the bytes are not
valid UTF-8, and `right` with the decoded text otherwise.
`encodeUtf8` is total: every Hydra string is valid Unicode and always encodes.

## Sequencing

Effects are sequenced with `bind`.

For example:

```hydra
bind
  (readFile (FilePath "input.txt"))
  (\result -> either
    (\err -> pure (left err))
    (\contents -> writeFile (FilePath "output.txt") contents)
    result)
```

has type:

```hydra
effect<either<FileError, unit>>
```

The type remains effectful.
The read must happen before the write because the write is constructed by the
continuation passed to `bind`.
The possible file error is also explicit in the result type.
Here `contents` is the `binary` produced by the read, passed straight to the write;
a program that needed the bytes as text would decode them with
`hydra.core.lib.text.decodeUtf8` first.

## Execution boundary

This design does not include a primitive such as:

```hydra
perform : effect<a> -> a
```

as an ordinary Hydra term-level operation.
Such a primitive would collapse an effectful computation into a plain value and
would resemble the unsafe or partial primitives Hydra avoids.

Instead, execution of an effect is a host or application boundary.
A Hydra program may expose an entry point such as:

```hydra
main : effect<unit>
```

and the host application decides how to interpret that effect.
This is analogous to running a program, not to calling a pure function inside
Hydra.

## Safety and totality

Hydra avoids primitives which hide failure or partiality.
The [strictness and precision](Coding-style#strictness-and-precision) guidance
states that Hydra should fail immediately with informative errors and should not
silently recover by returning defaults.
This principle motivated [#201](https://github.com/CategoricalData/hydra/issues/201),
which removed unsafe primitives such as `hydra.lib.maybes.fromJust`.

Effects follow the same discipline.
Effectful operations expose effectfulness in their result type.
Recoverable failures are represented with ordinary Hydra types such as
`either<e, t>`, rather than being hidden behind a pure type or an untyped
effect-level failure channel.

## Testing effectful operations

Hydra's hydra-kernel test suite can exercise effectful operations, not just pure ones.
Alongside the usual string-comparison test case, there is an *effectful* test case
whose `actual` is an `effect<string>` term: the test runner in each host executes
the effect (performing real host interactions such as file I/O) and compares the
produced string to the expected value.

Because effects cannot be reduced by Hydra's pure evaluator, an effectful test
case is only ever compiled to native target code and run — never routed through the
interpreter. File-based test cases operate within a temporary directory that the
runner guarantees is empty before each such case (currently the fixed path
`/tmp/hydra-testing`, assuming a *nix host). The same test cases run across every
host that implements the effect libraries, validating the implementations
uniformly. See the contributor-facing
[test suite architecture](https://github.com/CategoricalData/hydra/blob/main/docs/test-suite-architecture.md)
for how these cases are authored and mapped into each target.

Some effectful primitives cannot be tested this way, because the common runner
*is* the process whose environment they would manipulate. `exit` would terminate
the test runner itself; `readStdin` has no deterministic content to assert against,
since the runner does not control what is attached to its own standard input across
hosts. These primitives ship with native overlays on every host but carry no
common-suite test case — a deliberate, documented omission rather than an oversight.
By contrast, `writeStdout`/`writeStderr` *are* testable (a child harness can capture
what the primitive writes); their two test cases are only temporarily deferred while
the published-host cold-clone build catches up to the new primitives (tracked in
[#602](https://github.com/CategoricalData/hydra/issues/602); the structural fix so
this deferral is never needed again is
[#601](https://github.com/CategoricalData/hydra/issues/601)).

## Open questions

- Which additional effect libraries (randomness, networking, databases)
  should the standard library grow next? (Console I/O now exists via the
  `hydra.core.lib.system` standard-stream primitives above.)
- What conventions should hosts use for discovering and running `effect<unit>`
  entry points?
- Should the effectful-test temporary directory become configurable (it is the
  fixed `/tmp/hydra-testing` today)?
