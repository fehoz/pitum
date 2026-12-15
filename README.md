# pitum

pitum is a small TypeScript tool for backoff seq on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

pitum: compact cron utility for backoff seq (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Install

```sh
npm install github:fehoz/pitum
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pitum input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because @reboot and other macros are not portable across schedulers. A related trap is that quiet hours spanning midnight need wrap-around logic.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

@reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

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

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
