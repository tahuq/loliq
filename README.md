# loliq

loliq exists because heading guard on HTML pages kept going wrong in our scripts.

Heading guard checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about heading guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/loliq/releases) and [wiki](https://github.com/tahuq/loliq/wiki)

## The problem

Relative links resolve against the base element when one is present. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Setup

```sh
npm install github:tahuq/loliq
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx loliq sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N pages |

## Checks

- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] loliq page=1 relative links resolve against the base element when one is 
[WARN] loliq page=2 inline event handlers block a strict content security policy
[OK] loliq page=3 a canonical link only helps when it points to a reachable pa
[OK] loliq page=4 the lang attribute affects hyphenation and screen reader voi
[WARN] loliq page=5 heading levels are often skipped, which hurts navigation for
[FIXABLE] loliq page=6 browsers repair broken markup differently than strict parser
[OK] loliq page=7 relative links resolve against the base element when one is 
[WARN] loliq page=8 inline event handlers block a strict content security policy
[FIXABLE] loliq page=9 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
