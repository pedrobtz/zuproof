# State that two queries give the same result

`same(q1, q2)` claims that the queries `q1` and `q2` give the same rows,
in the same order, for every input: the same columns, of the same types,
with the same values, compared as
[`identical()`](https://rdrr.io/r/base/identical.html) compares them
(`NA` equal to `NA` and `NaN` to `NaN`, `-0` equal to `0`, `NA` not
equal to `NaN`). `same_total(q1, q2, col)` claims that they give the
same total of the column `col`: `zutable`'s `sum(col)` of each result,
compared the same way.

## Usage

``` r
same(q1, q2)

same_total(q1, q2, col)
```

## Arguments

- q1, q2:

  The queries: functions of the same input tables, each passed by its
  name.

- col:

  The column whose total is compared: a name, unquoted, or one string. A
  column of both results, of a type
  [`sum()`](https://rdrr.io/r/base/sum.html) takes.

## Value

The recorded claim, invisibly.

## Details

Both are claims about `q1`, recorded under the name it is passed by, as
[`claim()`](https://pedrobtz.github.io/zuproof/reference/claim.md)
records one: `check(q1, schema)` checks them, on input tables of that
schema, which `q2` takes too. The claim's description is made from the
call, as "same rows as q2" or "same total of col as q2", so a repeated
call replaces the earlier one. `q2` is recorded as it is when `same()`
is called.

A proof is about the two queries' exact results. A random table on which
`zutable` raises a value error in either query (an `int32` out of range)
has no result to compare, and tests nothing, as for
[`claim()`](https://pedrobtz.github.io/zuproof/reference/claim.md). A
counterexample is run through `zutable`, which gives the two queries
different rows (or totals) on it.

Refused, with an error of class `zuproof_claim_error`: queries that do
not take the same arguments, and, by
[`check()`](https://pedrobtz.github.io/zuproof/reference/check.md), for
`same()`, queries whose results have different columns.
[`check()`](https://pedrobtz.github.io/zuproof/reference/check.md)
refuses an `r()` node in either query, with an error of class
`zuproof_unsupported_error`.

## See also

[`check()`](https://pedrobtz.github.io/zuproof/reference/check.md),
which checks it;
[`claim()`](https://pedrobtz.github.io/zuproof/reference/claim.md) for a
claim about one query.

## Examples

``` r
library(zutable)
by_desk <- function(positions) {
  positions[pnl > 0L, .(total = sum(pnl)), by = desk]
}
by_desk_v2 <- function(positions) {
  positions[, .(desk, pnl)][pnl > 0L, .(total = sum(pnl)), by = desk]
}
same(by_desk, by_desk_v2)
same_total(by_desk, by_desk_v2, total)
```
