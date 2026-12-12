---
name: adr
description: |
  Write an architecture decision record (ADR) - a design issue, doc or comment that compares options and recommends one.
  Use when asked to "write an ADR", "raise a design issue", "document the options", or to write up a design decision.
---

# ADR

Write the ADR in this order.

## 1. Problem

- State the core problem first, then secondary concerns
- Name the constraints that rule out the obvious fix
- Phrase choices as choices ("we don't want to expose X"), not as impossibilities

## 2. Diagrams

Two Mermaid diagrams, each under its own heading:

- `## Before` - the system before the decision, adding its option letter (`## Before (option X)`) when it's in the table
- `## After (option Y, recommended)` - the recommended option

Show the same components in both, so the difference stands out.

## 3. Options

One table, with a column per option and rows for Description, Pros and Cons.

- Letter the options (A, B, C...) and mark the current and recommended ones in the column header, e.g. `⭐ C - ... (recommended)`
- Label the rows `Description`, `✅ Pros` and `❌ Cons`, since Markdown has no colour and emoji keep it editor agnostic
- Include the current approach, every option the user has raised (including ones they ruled out), and any other viable options
- Put bullets in cells as `<ul><li>...</li></ul>`
- Apply each pro or con to every option it fits, so the columns stay comparable
- Drop pros and cons that every option shares, since they don't affect the decision
- Keep bullets short, and cut cons that don't affect the decision

## 4. Other relevant info

Sections as needed, e.g.:

- Notes - caveats, alternatives and dependencies on other work
- Testing / research - what was tested or looked up, with the tool version, method and sources
- Config snippets, upstream issues

## 5. Next steps

A checklist (`- [ ]`) of concrete actions.

## Rules

- Open with the "🤖 Drafted by <agent>." line
- Only cite details tracked in git, so nothing from git-ignored files, local env, or the conversation (hostnames, sizes, credential handling)
- Link repos, issues, PRs and files as Markdown links
