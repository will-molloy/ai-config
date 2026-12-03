---
name: fold-commit
description: |
  Fold uncommitted changes into the earlier branch commit they belong to, then force-push.
  Use when asked to "fold", "fold it in", "fold into the commit", "fixup", or "squash this into X".
allowed-tools:
  - Bash
  - Read
---

## Instructions

Fold ALL uncommitted changes into an existing commit on the current branch,
rewrite the commits after it, and force-push the branch.

Use `/amend` instead when the target is the last commit and nothing needs pushing.

### Steps

1. **Guard: ensure we're on a feature branch:**
   ```bash
   branch=$(git branch --show-current)
   if [ "$branch" = "main" ] || [ "$branch" = "master" ]; then
     echo "ERROR: refusing to rewrite $branch"; exit 1
   fi
   ```

2. **Read the full diff and the branch's commits:**
   ```bash
   git diff
   git diff --staged
   base=$(gh pr view --json baseRefName --jq '.baseRefName' 2>/dev/null || echo "main")
   git fetch origin
   git log --oneline "origin/$base..HEAD"
   ```
   Read the ENTIRE diff. The user may have edited files since your last tool call.

3. **Check the remote hasn't moved:**
   ```bash
   git status -sb
   ```
   If the branch is behind its upstream (e.g. a stack was restacked after a parent PR merged),
   inspect the new remote commits and rebase onto them first. Never overwrite remote work.

4. **Pick the target commit:** the commit that introduced the lines being changed.
   Use the user's choice if they named one. Otherwise find it with
   `git log -L <start>,<end>:<file>` or `git blame`, and check its subject still describes
   the folded result. If the changes belong to different commits, fold each hunk separately.
   Never target a commit on the base branch.

5. **Commit as a fixup and autosquash:**
   ```bash
   git add -A
   git commit --fixup=<target>
   expected=$(git rev-parse HEAD)
   GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash --update-refs "<target>~1"
   ```
   `--update-refs` moves any stacked branches that sit on top of the rewritten commits.
   If the fold changes what the target commit does, reword its message to describe the
   folded result (follow the conventions in `/commit`).

6. **Verify the rewrite is identical:**
   ```bash
   git diff "$expected"
   ```
   This MUST be empty. If not, abort and investigate before pushing.

7. **Force-push with a lease:**
   ```bash
   git push --force-with-lease --no-verify
   ```
   Push every branch `--update-refs` moved as well. If an open PR's description mentions
   the folded change as a separate commit, update it.

### Rules
- Never rewrite main/master or commits already on the base branch
- Never skip pre-commit hooks on commit (`--no-verify` is only for the push)
- Never stage files that likely contain secrets (.env, credentials.json, etc.)
- The tree after the fold must equal the tree before it (`git diff $expected` is empty)
- Use `--force-with-lease`, never `--force`
