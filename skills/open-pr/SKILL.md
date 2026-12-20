---
name: open-pr
description: |
  Open a draft PR for the current branch, or update its existing PR. Commits, pushes, and writes the description.
  Use when asked to "open PR", "create PR", "raise PR", "draft PR", "update PR", "update PR description", or "refresh PR".
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---

## Instructions

Open a draft PR for the current branch, or update the branch's PR if it already has one.

### Input

`$ARGUMENTS` is optional and may contain the ticket ID (e.g. `PROJ-123`) or a PR number. If not provided, infer the ticket from the branch name.

### Steps

1. **Check state and find any existing PR:**
   ```bash
   git status --short
   gh pr view --json number,body,baseRefName 2>/dev/null
   base=$(gh pr view --json baseRefName --jq '.baseRefName' 2>/dev/null || echo "main")
   git log --oneline "origin/$base..HEAD"
   ```

2. **Commit if needed:** If there are uncommitted changes, stage and commit them with the ticket prefix, following `/commit`.

3. **Push:**
   ```bash
   git push -u origin HEAD --no-verify
   ```

4. **Write the description:**
   - **New PR:** use `.github/PULL_REQUEST_TEMPLATE.md` if it exists, otherwise the fallback format below.
     ```bash
     gh pr create --draft --title "TICKET-ID Description" --body-file <file>
     ```
   - **Existing PR:** the fetched body is the source of truth, since the user may have edited it.
     Update only the Proposed changes and Notes sections to match the branch, and keep everything else exactly as it is
     (GIFs, ticket and spec links, checkboxes, review sections, a "reviewed by my human" opening line).
     ```bash
     gh pr edit <number> --body-file <file>
     ```

### PR conventions
- Always create as **draft** (`--draft`)
- Title: `TICKET-ID <description>` in imperative mood (e.g. "Add unified form with X and Y", not "Unified form for X and Y"). No square brackets
- Write description bullets in imperative commit style - e.g. "Add X", "Remove Y", "Replace X with Y" - not passive meta-commentary like "Consolidated X" or "Changes were made to Y"
- Link tickets as markdown links where possible
- Link any related spec alongside the ticket URL if one exists
- For stacked PRs, set `--base` to the parent branch. Then register the chain as a GitHub stack with `gh stack link <pr> ...`, listing every PR from the bottom of the stack to the top. A `--base` chain alone isn't a stack

### Description structure (critical - read carefully)

The description covers the **final diff against the base branch** - what the code looks like NOW, not the incremental development history. Never describe intermediate steps ("collapse X into Y", "replace X with Y" when Y is the only thing that exists in the diff).

Lead with a one-line summary of the behavioural change - what the user/system sees differently.
Then a short bullet list of the key things the reviewer needs to know.

Don't list trivial details obvious from the diff.
The reviewer can read the code; the description tells them *what changed and why*, not *how*.

One list of bullets under "Proposed changes" (or whatever the repo template calls it). Sub-bullets are fine to group related detail under a top-level bullet - keep nesting to one level.

For stacked PRs, describe only what THIS branch adds on top of the base - not what the base PR already did.
Don't mention the stack itself - no "stacked on #N", "bottom of the stack", "merge in order" or "merge this first". The GitHub stack shows the order and parent.

#### Notes

Put what the reviewer should know but the diff doesn't do under a `## Notes` section, after "Proposed changes": caveats, rollout steps, dependencies on other PRs, and follow-ups. Use short bullets, and omit the section when there's nothing to say. Add it even when the repo template has no such section.

#### Tests

Omit the Tests section unless the PR is primarily about tests. Test changes are implied by code changes - listing them separately is noise.

### Fallback format (when no PR template exists)
```
Ticket: <link to ticket>

<1-2 sentence summary>

## Proposed changes
- <bullets>

## Notes
- <bullets, or omit the section>
```

### Rules
- Before creating or updating a PR, grep for TODO comments referencing the current ticket (e.g. `TODO.*PROJ-XXXXX`) and resolve them. TODOs referencing other tickets are fine to leave.
- When updating a stacked PR, also update the PRs above it if their descriptions mention the change
- Return the PR URL, then run /loop-ready-pr on the PR
- After /loop-ready-pr finishes, mention /review, /clean-commits and /pr-comments as optional next steps
- Never push to main/master
- Always link repos, PRs, issues as markdown links - never bare text references
