# Check the claims about a query in Lean

`check()` translates the query `q` into Lean, as
[`lean_source()`](https://pedrobtz.github.io/zuproof/reference/lean_source.md)
does, states each claim recorded about it with
[`claim()`](https://pedrobtz.github.io/zuproof/reference/claim.md) as a
Lean theorem, and reports how far each one got:

## Usage

``` r
check(q, schema, tests = 100L, seed = NULL, lean = NULL)
```

## Arguments

- q:

  The query: a function of its input tables, made of `zutable` brackets,
  as
  [`zutable::zt_plan()`](https://pedrobtz.github.io/zutable/reference/zt_plan.html)
  takes it.

- schema:

  The schema of the query's input, from
  [`zutable::schema()`](https://pedrobtz.github.io/zutable/reference/schema.html),
  or a list of schemas named by the query's arguments.

- tests:

  The number of random tables Plausible tries on a claim the script does
  not prove: a whole number from 1.

- seed:

  The seed of Plausible's random tables, and of the random inputs of the
  translations' differential tests: a whole number from 0, or `NULL` for
  one drawn from R's random number generator. The report records it.

- lean:

  The directory of your Lean modules, which define what
  [`lean_as()`](https://pedrobtz.github.io/zuproof/reference/lean_as.md)
  names, or `NULL`: a path. `check()` adds it to its Lake project as a
  library and imports every module in it but those under `Proofs/`,
  writing nothing there; the build output stays in the project. Each
  module's path must be ASCII Lean identifiers (`Risk/Loss.lean` is
  `Risk.Loss`), and its first part none of the roots Lean, Plausible and
  zuproof's project take: `Lean`, `Init`, `Std`, `Lake`, `Plausible`,
  `ZuProof`, `Checks`, `Golden`, `Test` and `GenGolden`.

## Value

A report, of class `zuproof_report`, which prints the claims and their
status: a list of `query`, the query's name; `status`, each claim's
status named by its description; `claims`, per claim its `description`,
`claim`, `status`, the Lean `statement`; for a proven claim its
`reading` (`"float"` or `"exact"`) and `axioms`, the axioms the proof
rests on as Lean's `#print axioms` lists them; for a claim with no exact
reading, `refused`, the condition saying why; and for a false claim its
`counterexample` (a data frame, or a list of them named by input for a
query of several inputs) and `replay` (whether `zutable`'s result on it
violates the claim); for a claim tested in `zutable`, `note`;
`assumptions`; `seed`; `tests`; `translations`, per `r()` node its
`text`, `level` (1, not modelled; 2,
[`lean_as()`](https://pedrobtz.github.io/zuproof/reference/lean_as.md);
3, its body), `definition` and `inputs`, the number its differential
test ran; `glosses`, what the axioms of the `r()` nodes mean, by name;
and `project`, the Lake project's directory.

## Details

- **proven**: zuproof's automatic script, a fixed sequence of Lean
  tactics, proved it for every input table of the schema (tier 1). The
  report lists the axioms the proof rests on beyond Lean's own, as
  Lean's `#print axioms` prints them;

- **tested**: the script could not prove it, and Plausible, Lean's
  random tester, found no counterexample among `tests` random tables
  (tier 2). A tested claim is never reported as proven;

- **false**: Plausible found an input table on which the claim fails.
  The report shows it as a data frame, and `check()` runs it through
  `zutable` to confirm that `zutable` also gives a result on which the
  claim fails;

- **unknown**: Plausible found too few random tables that meet the
  claim's hypotheses (NOT NULL columns,
  [`assume()`](https://pedrobtz.github.io/zuproof/reference/claim.md)).

## What runs where

`check()` writes a Lake project, Lean's build system, into
`tools::R_user_dir("zuproof", "cache")`, with the query, the claims and
one file per proof attempt and per test, and runs `lake` there. The
project depends on zuproof's Lean model, `ZuProof`, and on Plausible,
which the first `check()` downloads and builds: a minute or so, once.
Later checks build only what changed.

It needs a Lean toolchain: see
[`install_elan()`](https://pedrobtz.github.io/zuproof/reference/install_elan.md)
for where it looks, and for how to install one. Without one it stops
with an error of class `zuproof_toolchain_error`;
[`lean_source()`](https://pedrobtz.github.io/zuproof/reference/lean_source.md)
needs none.

The option `zuproof.lean_path` (or the environment variable
`ZUPROOF_LEAN_PATH`), the `lean` directory of a copy of zuproof's
repository, makes the project use that copy of `ZuProof` rather than the
one zuproof's release pins.

## float64

A claim on a query that computes a `float64` is tried twice. First on
Lean's `Float`, which is `zutable`'s double: a claim that does not look
at `float64` values (one row per key) is proven there with no axiom.
Then on the query's exact reading, the same formula over exact
rationals, its `float64` inputs read through the axiom
`ZuProof.float64_exact`, which the report lists. Such a proof covers the
formula, not rounding, `NaN` or the infinities, which the random tables
test. The exact reading has no
[`sqrt()`](https://rdrr.io/r/base/MathFun.html),
[`exp()`](https://rdrr.io/r/base/Log.html),
[`log()`](https://rdrr.io/r/base/Log.html) or `^`, nor a constant that
is not finite: a claim that needs one is not proven, the report says
why, and it is tested.

## Random tables

Each column's values come from a small set, so that a table of a few
rows already has `NA`s, duplicate keys, ties and groups a `where`
empties; a NOT NULL column has no `NA`. A counterexample is shrunk to
fewer rows before it is reported. A claim is tested on the query as
`zutable` runs it: an input on which `zutable` raises a value error (an
`int32` overflow) has no result, and no claim fails on it. A proof is
about the query's exact result, which is `zutable`'s wherever `zutable`
gives one.

## r() nodes

A query's `r()` nodes are read as
[`lean_as()`](https://pedrobtz.github.io/zuproof/reference/lean_as.md)
describes. A translated node (a
[`lean_as()`](https://pedrobtz.github.io/zuproof/reference/lean_as.md)
definition, or a body of `zutable`'s vocabulary) is tested on 10000
inputs before any proof, and a difference stops `check()` with an error
of class `zuproof_translation_error`; the report lists the node's axiom
beside each proof that uses it. A node that is not translated is an
axiom of its whole columns: a claim that does not depend on its values
can still be proven, and the others are tested in `zutable` itself, on
random tables drawn as Plausible draws them, since Lean cannot run an
axiom. Such a claim is never proven by a test, and the report notes
"tested in zutable; r() not modelled".

## Two queries

A [`same()`](https://pedrobtz.github.io/zuproof/reference/same.md) or
[`same_total()`](https://pedrobtz.github.io/zuproof/reference/same.md)
claim about `q` compares it with a second query, translated beside it on
the same input tables. Its proof, tests and counterexample are those of
a claim, the counterexample run through `zutable` with both queries.

## See also

[`claim()`](https://pedrobtz.github.io/zuproof/reference/claim.md) and
[`assume()`](https://pedrobtz.github.io/zuproof/reference/claim.md) to
state what to check,
[`same()`](https://pedrobtz.github.io/zuproof/reference/same.md) and
[`same_total()`](https://pedrobtz.github.io/zuproof/reference/same.md)
to compare two queries.

## Examples

``` r
if (FALSE) { # \dontrun{
library(zutable)
by_desk <- function(positions) {
  positions[pnl > 0L, .(total = sum(pnl), n = count()), by = desk]
}
claim(by_desk, "one row per desk", !anyDuplicated(desk))
claim(by_desk, "every desk has a position", all(n >= 1L))
check(by_desk, schema(desk = string, pnl = int32))
} # }
```
