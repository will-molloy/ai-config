---
name: handoff
description: |
  Write a handoff prompt that lets another capable agent pick up the agreed plan.
  Use when asked to "hand off", "write a handoff", or "make a handoff prompt".
---

# Handoff

Write a prompt for another highly capable, trusted agent to carry out the plan agreed in this conversation.
The user copies and pastes it, so output it as one fenced Markdown block and nothing else of substance.

## Include

- The goal and the agreed plan
- Decisions already made, with the reason where the agent might otherwise revisit them
- Context the agent can't discover itself - constraints, preferences, links
- Where to start - repos, files, branches

## Rules

- Trust the agent. Don't be overly defensive or micromanage steps it can work out.
- Leave out what the agent can read from the code or repo.
- Don't write it to a file or send it anywhere.
