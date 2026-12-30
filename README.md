# qutuk

qutuk grew out of a script I kept copying between projects to handle bool score in environment files.

qutuk: compact env utility for bool score (typescript)


## Links

- [Releases](https://github.com/tahuq/zaguh/releases) and [wiki](https://github.com/tahuq/zaguh/wiki)

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that variable expansion like ${VAR} is loader-specific.

## Usage

```sh
npx qutuk input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:tahuq/zaguh
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones.

## Example report

```
qutuk: variable 1: ok - .env files have no single standard for quoting or escaping
qutuk: variable 2: ok - variable expansion like ${VAR} is loader-specific
qutuk: variable 3: warn - export prefixes are accepted by some loaders and not others
qutuk: variable 4: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

qutuk only handles bool score for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest variable that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
