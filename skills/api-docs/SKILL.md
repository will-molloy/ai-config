---
name: api-docs
description: |
  Pass over the current diff for API naming and inline documentation, as if publishing it to developers.
  Use when asked to "do an API pass", "document the diff", "doc pass", or "api-docs".
---

# API docs

Pass over the diff for API naming and inline documentation.
Write as if the code ships as a public library for outside developers.

## Scope

The branch diff against its base, plus uncommitted changes.

## Documentation

- Document every new or changed public type, function and field in the language's idiomatic doc-comment style
- Aim for docs that are readable and explain intent, without being complicated
- Avoid jargon and overuse of semicolons
- Follow the global doc-comment and prose rules

## Naming

- Make every new or changed variable, function, type and module name idiomatic for the language
- Rename where the current name fights the language's conventions or misdescribes the thing

## Rules

- Keep behaviour unchanged
- Report renames in a short list, since they affect callers
