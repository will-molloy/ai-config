---
name: clean-commits
description: |
  Rewrite branch history, including uncommitted changes, into incremental, reviewable commits, optionally split into a PR stack.
  Use when asked to "clean commits", "clean up commits", "rewrite history", "organize commits",
  "tidy up the branch", "break this into incremental commits", "stack this", "fold", "fold it in",
  "fixup", or "squash this into X".
allowed-tools:
  - Bash
  - Read
---

## Instructions

1. **Read and follow** the commit conventions in `~/.claude/skills/commit/SKILL.md`.
2. Rewrite the current branch's commits, plus any uncommitted changes, into a stack of
   incremental commits against the base branch. Split the commits into a PR stack when the
   branch is too big to review as one PR.

Use `/amend` instead when the only change belongs in the last commit and nothing needs pushing.

### Steps

1. **Guard: ensure we're on a feature branch:**
   ```bash
   branch=$(git branch --show-current)
   if [ "$branch" = "main" ] || [ "$branch" = "master" ]; then
     echo "ERROR: refusing to rewrite $branch"; exit 1
   fi
   ```

2. **Check the remote hasn't moved:**
   ```bash
   git fetch origin
   git status -sb
   ```
   If the branch is behind its upstream (e.g. a stack was restacked after a parent PR merged),
   inspect the new remote commits and rebase onto them first. Never overwrite remote work.

3. **Read the PR description, if a PR exists, to understand the intended structure:**
   ```bash
   gh pr view --json body --jq '.body'
   ```
   The PR description's Changes and Refactoring sections suggest the logical
   groupings. Each section or distinct bullet group is a candidate commit.
   Refactoring that is unrelated to the main feature should be a separate commit.

4. **Identify the base branch and read the diff:**
   ```bash
   base=$(gh pr view --json baseRefName --jq '.baseRefName' 2>/dev/null || echo "main")
   git log --oneline "origin/$base..HEAD"
   git diff "origin/$base..HEAD"
   git diff HEAD
   git status --short
   ```
   Read the ENTIRE diff, including uncommitted and untracked changes. The user may have
   edited files since your last tool call. Map each change to a commit group.

5. **Plan the commits:**
   Stack the commits so each one ships an increment of working functionality
   that a reviewer can read on its own. Each commit should:
   - Build on the commits before it (no forward references)
   - Include tests alongside the code they test
   - Map to a group from the PR description, where one exists

   Size commits between the extremes - no trivial commits, and no mega commit.
   A typical split: refactoring first, then the data layer, then each
   service/domain area that was changed. Don't collapse separate bullet groups
   into one commit just because they're in the same PR section - if the
   description lists them separately, they're likely separate commits.

   If the existing commits already match the plan and the uncommitted changes only
   fix them, fold instead of rewriting (step 6). Otherwise rewrite (step 7).

6. **Fold uncommitted changes into existing commits:**
   For each hunk, the target is the commit that introduced the lines being changed.
   Use the user's choice if they named one. Otherwise find it with
   `git log -L <start>,<end>:<file>` or `git blame`. Never target a commit on the base branch.
   ```bash
   git add <files or -p hunks for one target>
   git commit --fixup=<target>
   # repeat per target, then:
   expected=$(git rev-parse HEAD)
   GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash --update-refs "origin/$base"
   ```
   If a fold changes what its target commit does, reword the target's message to describe
   the folded result. Skip to step 8.

7. **Rewrite the branch:**
   Commit any uncommitted work first, so the verify step covers it:
   ```bash
   git add -A && git commit -m "wip"   # only if there are uncommitted changes
   expected=$(git rev-parse HEAD)
   git reset --soft "origin/$base"
   git reset HEAD -- .
   ```
   Then selectively stage and commit in order using `git add <specific files>`.
   Use `git add -N <file>` for new files before `git add -p`.

8. **Verify the rewrite is identical:**
   ```bash
   git diff "$expected"
   ```
   This MUST be empty. If not, abort and investigate before pushing.

9. **Split into a PR stack, if warranted:**
   Propose a stack when the commits form groups that each make a reviewable PR on their own,
   and the whole branch is too big to review as one. Confirm the split with the user before
   creating branches or PRs.
   - Keep the current branch as the top of the stack, so its existing PR stays
   - Create a branch at the last commit of each lower group, named per the branch conventions:
     ```bash
     git branch <group-branch> <last-commit-of-group>
     ```
   - Push each new branch, then open a draft PR per branch following `/open-pr`, with `--base`
     set to the branch below it
   - Retarget the current branch's PR to the branch below it: `gh pr edit --base <group-branch>`
   - Register the stack with `gh stack link`, listing every PR from bottom to top

10. **Force-push with a lease:**
    ```bash
    git push --force-with-lease --no-verify
    ```
    Push every branch `--update-refs` moved as well. Update each affected PR description
    to cover only what its branch adds (follow `/update-pr`).

### Rules
- Never rewrite main/master or commits already on the base branch
- Only rewrite commits between `origin/$base` and `HEAD`
- Never skip pre-commit hooks on commit (`--no-verify` is only for the push)
- Never stage files that likely contain secrets (.env, credentials.json, etc.)
- Verify the branch builds after the final commit
- The end state must be identical to before the rewrite (`git diff $expected` is empty)
- Use `--force-with-lease`, never `--force`
