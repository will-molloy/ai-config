---
name: open-pr
description: |
  Create a draft PR for the current branch. Commits, pushes, and opens the PR.
  Use when asked to "open PR", "create PR", "raise PR", or "draft PR".
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---

## Instructions

Create a draft PR for the current branch.

### Input

`$ARGUMENTS` is optional and may contain the ticket ID (e.g. `PROJ-123`). If not provided, infer it from the branch name.

### Steps

1. **Check state:**
   ```bash
   git status --short
   git log --oneline origin/main..HEAD
   ```

2. **Commit if needed:** If there are uncommitted changes, stage and commit them with the ticket prefix.

3. **Push:**
   ```bash
   git push -u origin HEAD --no-verify
   ```

4. **Check for PR template:**
   ```bash
   cat .github/PULL_REQUEST_TEMPLATE.md 2>/dev/null
   ```
   If a template exists, use it. Otherwise use the fallback format below.

5. **Create draft PR:**
   ```bash
   gh pr create --draft --title "TICKET-ID Description" --body "$(cat <<'EOF'
   ...
   EOF
   )"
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
- Before creating a PR, grep for TODO comments referencing the current ticket (e.g. `TODO.*PROJ-XXXXX`) and resolve them. TODOs referencing other tickets are fine to leave.
- When pushing to a branch with an open PR, update the PR description to reflect the latest changes (follow the same PR conventions above)
- Return the PR URL, then run /loop-ready-pr on the PR
- After /loop-ready-pr finishes, mention /review, /clean-commits and /pr-comments as optional next steps
- Never push to main/master
- Always link repos, PRs, issues as markdown links - never bare text references
