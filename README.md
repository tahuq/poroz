# poroz

poroz exists because tz embed on calendar files kept going wrong in our scripts.

Tz embed checks for calendar files (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/poroz/releases)
- [Wiki](https://github.com/tahuq/poroz/wiki)

## Setup

```sh
npm install github:tahuq/poroz
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx poroz sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N events |

## The problem

What goes wrong in practice: all-day events use DATE values, not midnight date-times; and separately, VTIMEZONE blocks can disagree with the current IANA rules.

## Checks

- UID collisions make clients merge unrelated events.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[FIXABLE] poroz event=1 all-day events use DATE values, not midnight date-times
[OK] poroz event=2 VTIMEZONE blocks can disagree with the current IANA rules
[WARN] poroz event=3 UID collisions make clients merge unrelated events
[OK] poroz event=4 lines longer than 75 octets must be folded
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
