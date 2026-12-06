# Incident Write-Up Template

- **Challenge ID:** `L<level>-<id>`
- **Level:** `L1` / `L2` / `L3` / `L4` / `L5`
- **Date:** `YYYY-MM-DD`
- **Timebox:** `<minutes/hours>`
- **Elapsed Time:** `<minutes/hours>`
- **Hints Used:** `0`

## Symptom

Describe the observed failure, error messages, failing test output, or anomalous metrics/logs.

## Ranked Hypotheses

1. **Hypothesis 1 (most likely):** ...
2. **Hypothesis 2:** ...
3. **Hypothesis 3:** ...

## Evidence

Record exact commands run, logs, traces, counters, breakpoints, or test observations used to confirm or rule out each hypothesis.

## Root Cause

State the underlying defect and the exact mechanism by which it produces the symptom.

## Fix

Summarize the minimal change made and why it resolves the root cause.

## Regression Test

Describe the automated test added (or updated) that fails before the fix and passes after.

## Prevention

Note any guardrails, invariants, static checks, observability, or design improvements that would prevent this class of bug in the future.
