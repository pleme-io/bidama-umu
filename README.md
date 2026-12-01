# bidama-umu

umu (有無): presence or absence — blue's Option: `some(v)` and `none` as `{some: true, value: v}` and `{some: false}`, `some(nil)` refused, `fold` the one eliminator, the combinators built on it, `from_nil`/`to_nil` at the seam with nil code, and `ok_or`/`to_option` across to kyohi's result; `?` reads it in a `def` body

umu (有無): a blue bidama: presence or absence — blue's Option

## Use

In a project's Bluefile:

```
source("bidama-umu", "github:pleme-io/bidama-umu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("umu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/umu/umu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/umu` with its history.
