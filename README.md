# wivej

Lint-style form stats checks for HTML pages, implemented in TypeScript with zero dependencies.

Form stats checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/wivej/releases) and [wiki](https://github.com/tahuq/wivej/wiki)

## Quick start

```sh
npx wivej sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the lang attribute affects hyphenation and screen reader voice; and separately, inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/wivej
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers repair broken markup differently than strict parsers.
- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--stop` | halt after the first failing check |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] wivej page=1 the lang attribute affects hyphenation and screen reader voi
[OK] wivej page=2 inline event handlers block a strict content security policy
[OK] wivej page=3 browsers repair broken markup differently than strict parser
[WARN] wivej page=4 relative links resolve against the base element when one is 
[FIXABLE] wivej page=5 heading levels are often skipped, which hurts navigation for
[WARN] wivej page=6 a canonical link only helps when it points to a reachable pa
[WARN] wivej page=7 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] wivej page=8 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
