# Formal specification — FR-008 (no double-booking)

**Language/tool:** CafeOBJ 1.6.2

**Requirement formalized:** FR-008 — Assign and schedule. Specifically, the
implicit rule that a facilities supervisor must not assign a technician to a
visit window that overlaps a visit window that technician is already
assigned to.

## Files

- `fr-008-no-double-booking.cafe` — the module: sorts, operators, and
  equations, with a comment above each statement citing the FR-008 sentence
  it comes from, and a block at the top listing every assumption not stated
  in `spec.md`.
- `fr-008-reduce-commands.cafe` — loads the module and runs the `reduce`
  commands (two expected `true`/accepted, two expected `false`/rejected —
  including a back-to-back case and an overlapping case — plus `safeAdd`/
  `remove` checks).
- `run-log.txt` — captured output of running the commands below; every
  `reduce` matched its expected result on the first run with no errors.

## How to run

```sh
cd formal
cafeobj -batch fr-008-reduce-commands.cafe
```

(Requires CafeOBJ: `brew install cafeobj`.)
