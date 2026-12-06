# incident-lab

Public debugging-practice lab containing self-contained incident challenges and debugging write-ups.

This repository contains **challenges and write-ups only** — no base system implementations, reference solutions, or bug hints.

## Challenge Ladder (L1–L5)

| Level | Timebox | Format |
| --- | --- | --- |
| **L1** | 15 min | One file with a failing test |
| **L2** | 30 min | Several files, symptoms-only ticket |
| **L3** | 45 min | Write your own repro |
| **L4** | 60–90 min | Two interacting bugs, or needs `dotnet-counters` / `dotnet-trace` / `dotnet-dump` |
| **L5** | 2–3 h | `docker-compose` incident with metrics and logs only |

## Structure

- `challenges/L1` through `challenges/L5` — Incident challenges grouped by difficulty tier
- `writeups/` — Completed incident postmortems and debugging notes
- `writeups/TEMPLATE.md` — Standard write-up template

## Workflow

1. Pick a challenge under `challenges/L<n>/`.
2. Start a timer matching the level's timebox.
3. Reproduce the symptom, form ranked hypotheses, gather evidence, apply a minimal fix, and add a regression test.
4. Record your findings in `writeups/` using `writeups/TEMPLATE.md`.

## Running Tests

From inside a challenge directory (or from the root when a solution file is present):

```bash
dotnet test
```
