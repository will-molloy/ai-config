---
name: simplify
description: |
  Pass over the current diff for simplifications that cut net code.
  Use when asked to "simplify", "simplify the diff", or "cut code".
---

# Simplify

Pass over the diff and apply simplifications that leave less code than before.

## Scope

The branch diff against its base, plus uncommitted changes.
Read all of it before changing anything.

## Look for

- Defensive validation of values that are already asserted upstream, or whose failure produces an acceptable error downstream
- Overly general functions that serve one caller
- Small helpers used once - inline them
- Tests that are redundant or don't earn their keep

## Rules

- Every change must reduce net lines. Skip simplifications that trade one shape for another of the same size.
- Preserve behaviour, except for removed checks that are redundant by the criteria above.
- There may be nothing to simplify. If so, say so and change nothing.
- Report each change in one line, with the reason.
