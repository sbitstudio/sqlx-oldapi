# Updating sqlx-oldapi fork

- `upstream` = original repo: https://github.com/sqlpage/sqlx-oldapi
- `origin` = my fork: https://github.com/sbitstudio/sqlx-oldapi
- `main` = exact mirror of upstream (no own commits)
- `feature` = my changes, kept on top of `main`

## One-time setup

Check the remotes:

```bash
git remote -v
```

If `upstream` is missing, add it:

```bash
git remote add upstream https://github.com/sqlpage/sqlx-oldapi.git
```

## Part 1: Update main from upstream

1. Make sure the working tree is clean (commit or stash anything pending):

   ```bash
   git status
   ```

2. Download the latest commits from both remotes:

   ```bash
   git fetch upstream
   git fetch origin
   ```

3. Switch to `main`:

   ```bash
   git checkout main
   ```

4. Move `main` forward to match upstream:

   ```bash
   git merge --ff-only upstream/main
   ```

   If this fails, `main` has commits that upstream does not have. Stop and investigate.

5. Push the updated `main` to my fork (plain push, no force):

   ```bash
   git push origin main
   ```

## Part 2: Update the feature branch

1. Switch to the feature branch:

   ```bash
   git checkout feature
   ```

2. Make sure it matches GitHub:

   ```bash
   git status
   ```

   It should say "up to date with 'origin/feature'". If it says "behind", run `git pull` first.

3. Replay my commits on top of the updated `main`:

   ```bash
   git rebase main
   ```

   If there is a conflict: fix the files, then

   ```bash
   git add <fixed-files>
   git rebase --continue
   ```

   To cancel and return to the state before the rebase:

   ```bash
   git rebase --abort
   ```

4. Check the result. My commit should be on top, upstream's latest commit right below it:

   ```bash
   git log --oneline -5
   ```

5. Optional: check that it still builds:

   ```bash
   cargo check
   ```

6. Push the feature branch. Force is needed because the rebase rewrote my commit:

   ```bash
   git push --force-with-lease origin feature
   ```

## Expected result on GitHub

- `main`: even with `sqlpage/sqlx-oldapi:main`
- `feature`: 1 commit ahead, 0 behind

## Notes

- Nothing here changes the original repo; I only fetch from `upstream`.
- No pull request is created by pushing to my fork.
- Never force-push `main`; only `feature` needs it.
