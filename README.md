# rojuw

This began life as a snippet that followed me around between codebases whenever I needed key summary for JSON files.

rojuw: a little TypeScript program doing key summary on JSON


## Docs

- [Usage](./USAGE.md): flags and return codes
- [Design](./DESIGN.md): scope and report shape
- [Common questions](./FAQ.md): all about key summary
- [Release notes](./CHANGELOG.md): what each version changed
- [Worked samples](./EXAMPLES.md): inputs beside their output
- [Downloads](https://github.com/fehoz/rojuw/releases) and the [wiki](https://github.com/fehoz/rojuw/wiki)

## Motivation

People tend to run into this only at the margins, so mistakes are easy: a recursive reader may blow its stack on very deep arrays, and whole numbers past 2^53 get rounded once they become IEEE-754 doubles.

## Running

```sh
npx rojuw payload.json
```

From a program:

```ts
import { run } from "./index";

const exitValue = run(["--report", "payload.json"]);
console.log(exitValue);
```

You get 0 if all documents are fine and 1 if any of them wants a look; malformed input makes the process exit with status 4.

## Tricky inputs covered

- RFC 8259 permits repeated member names, yet usually just the final value survives parsing.
- Many strict readers choke when a UTF-8 BOM precedes the opening curly bracket.
- JavaScript will happily print Infinity or NaN, but JSON accepts neither.

## Setup

```sh
npm install github:fehoz/rojuw
```

Zero runtime dependencies. Node 20 and later are tested.

## Switches

| Switch | Meaning |
|---|---|
| `--quiet` | silent mode, where the return code is your only signal |
| `--max N` | caps processing at N documents |
| `--report json` | emits one JSON record per line for each finding |
| `--strict` | bails at the earliest issue rather than gathering every one |
| `--stdin` | takes input from the pipe and not from a named file |

## Shortcomings

Regional formats get noticed, though no conversion is attempted.

## Sending changes

Attach the precise file that goes wrong, since catching odd cases is the entire reason rojuw exists.

## JSON notes

Very deep nesting can overflow parsers built on recursion. Large integers beyond 2^53 are not exact as doubles. Repeated keys pass the spec, though earlier values are usually dropped. A leading byte order mark upsets fussy readers. Neither NaN nor Infinity belongs in a JSON file. Since member ordering carries no meaning, you must sort on purpose to get canonical text.

## Sample run

```
rojuw: document 1: ok - member "id" appears twice; only the later value would 
rojuw: document 2: warn - value 9007199254740993 exceeds the exact range of a dou
rojuw: document 3: ok - file starts with a BOM ahead of the first curly bracket
rojuw: document 4: ok - nesting reaches 12000 levels, risky for recursive code
rojuw: document 5: ok - literal NaN found at offset 87, which the format forbi
rojuw: document 6: warn - keys are unsorted, so canonical output would reorder th
rojuw: document 7: ok - Infinity found where a finite number was expected here
rojuw: document 8: ok - member "name" repeated inside the second nested object
```

## How it is tested

Each tricky input above runs through index.ts, and must match its saved output exactly. A bug fix brings its own fixture.

## Principles

Findings are printed on stdout while errors use stderr. Out of the box it is strict, and switches loosen it. Output order is stable because findings are sorted.

## Versions

- 0.1.0: the initial version.
