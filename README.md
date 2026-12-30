# pigel

pigel grew out of a script I kept copying between projects to handle b64url stats in checksums and digests.

pigel: compact hash utility for b64url stats (typescript)


## Links

- [Releases](https://github.com/gomyx/gosow/releases) and [wiki](https://github.com/gomyx/gosow/wiki)

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:gomyx/gosow
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pigel input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
pigel: digest 1: ok - base64 and base64url encodings differ in two characters and 
pigel: digest 2: ok - hex digests may be upper or lower case for the same value
pigel: digest 3: fix - the same file hashed in text mode on Windows can differ
pigel: digest 4: fix - SRI strings prefix the algorithm name, which plain digests l
pigel: digest 5: fix - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

pigel only handles b64url stats for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
