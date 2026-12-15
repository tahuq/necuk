# necuk

Use necuk when you want dtend infer on calendar files to fail loudly in CI instead of quietly in production.

Dtend infer checks for calendar files (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/necuk/releases)
- [Wiki](https://github.com/tahuq/necuk/wiki)

## Setup

```sh
npm install github:tahuq/necuk
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx necuk sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: exceptions to a recurrence are stored as separate RECURRENCE-ID events. Example two: recurrence rules with time zones expand differently across DST changes.

## Checks

- All-day events use DATE values, not midnight date-times.
- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads events incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded.

## Example run

```
[FIXABLE] necuk event=1 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] necuk event=2 recurrence rules with time zones expand differently across D
[WARN] necuk event=3 all-day events use DATE values, not midnight date-times
[OK] necuk event=4 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- No release yet.
