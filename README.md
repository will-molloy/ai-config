# ai-config

Config for AI coding agents.

> Written for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Most of it is plain markdown, so it adapts to any tool that accepts system prompts or instruction files - expect to swap a few tool and slash-command names.

## Global config

### Install

Copy `global/AGENTS.md` into your agent's config directory (e.g. `~/.claude/CLAUDE.md`).

(Optional) Fill in the Tech and Domain sections with a high-level description that applies globally (project-specific details belong in each repo's own config).

## Skills

### Install

Symlink the skills you want into your agent's skills directory (e.g. `~/.claude/skills/`).

### Git

| Skill            | Description                                              |
|------------------|----------------------------------------------------------|
| `/commit`        | Stage all changes and commit with a detailed message     |
| `/amend`         | Stage all changes and amend the previous commit          |
| `/push`          | Stage, commit, and push in one step                      |
| `/rebase`        | Rebase a branch onto its base branch                     |
| `/clean-commits` | Rewrite history into incremental commits or a PR stack   |

### Pull Requests

| Skill            | Description                                              |
|------------------|----------------------------------------------------------|
| `/open-pr`       | Create a draft PR for the current branch                 |
| `/update-pr`     | Update an existing PR description to match the branch    |
| `/loop-ready-pr` | Loop agent review and CI until the PR is green           |
| `/pr-comments`   | Review unresolved PR comments and create a task list     |
| `/check-review`  | Sanity-check your PR review for wrong claims and misses  |

### Code

| Skill            | Description                                              |
|------------------|----------------------------------------------------------|
| `/simplify-code` | Pass over the diff for simplifications that cut net code |

### Testing

| Skill            | Description                                              |
|------------------|----------------------------------------------------------|
| `/mutation-test` | Run mutation testing to find test gaps                   |

### Docs

| Skill            | Description                                              |
|------------------|----------------------------------------------------------|
| `/adr`           | Write an ADR comparing options and recommending one      |
| `/api-docs`      | Pass over the diff for API naming and inline docs        |

### Agents

| Skill            | Description                                              |
|------------------|----------------------------------------------------------|
| `/handoff`       | Write a handoff prompt for another agent                 |

### Third-party

| Skill repo                                   | Description                            |
|----------------------------------------------|----------------------------------------|
| [gstack](https://github.com/garrytan/gstack) | `/browse`, `/qa`, `/review`, and more. |
