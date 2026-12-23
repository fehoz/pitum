# pitum

The pitum CLI is a lightweight TS validator for crontab retry-delay sequences, printing problems and returning a meaningful result to your shell.

pitum: a crontab retry-delay sequence checker (TS)

## Motivation

This exists since shorthand such as @reboot is not understood by every scheduler. Another pitfall: a silent period that crosses midnight has to wrap around.

## Setup

```sh
npm install github:fehoz/pitum
```
No runtime packages; tried on Node 20+.

## Running the command

```sh
npx pitum input.cron
```
As a library:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```
The process returns 0 if all expressions are fine, 1 if anything deserves a look, and 4 when the input is invalid.

## Switches

| Switch | Behaviour |
|---|---|
| `--quiet` | stay silent and just return the code |
| `--max N` | process no more than N expressions |
| `--strict` | stop at the earliest failure rather than gathering every one |

## Tricky situations covered

- A sixth seconds column is allowed by certain cron variants and refused by the rest.
- Unless you state a time zone, the machine's clock settles it.
- Traditional cron combines the month-day and weekday fields with OR rather than AND.

## Questions and answers

**Will repeated runs match?**
They will. Results are ordered, so identical input gives identical text both times.

**Is it usable in a build pipeline?**
It is. Rely on the return codes, and add `--report json` when a program needs the details.


## Reporting problems

The most helpful bug report includes a small input that fails.

## Cron pitfalls in brief

Shorthand such as @reboot is not understood by every scheduler. A silent period crossing midnight has to wrap around. A sixth seconds column is allowed by certain variants and refused by the rest. Without a stated time zone, the machine's clock settles it. Traditional cron combines month-day and weekday with OR rather than AND. Clock changes for summer time may drop a scheduled hour or run it twice.

## Sample findings

```
pitum: expression 1: fix - @reboot and other macros are not portable across schedulers
pitum: expression 2: ok - quiet hours spanning midnight need wrap-around logic
pitum: expression 3: warn - some implementations accept seconds as a sixth field and oth
pitum: expression 4: warn - time zones must be explicit or the host clock decides
pitum: expression 5: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
pitum: expression 6: ok - daylight-saving transitions can skip or repeat a scheduled h
pitum: expression 7: ok - @reboot and other macros are not portable across schedulers
pitum: expression 8: ok - quiet hours spanning midnight need wrap-around logic
```
## Test suite

Each pitfall runs through index.ts and must match a saved report byte for byte. Add both files for any bug you repair.

## Principles

Ordering is fixed to keep output steady. Ambiguous input is reported instead of being silently interpreted. All behaviour comes from switches; no settings file exists.

## Releases

- 0.1.0: the initial version.

## More reading

- [How to use it](./USAGE.md)
- [How it is built](./DESIGN.md)
