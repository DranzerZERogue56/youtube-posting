# Bug log

Times are Central (UTC-6) on 2026-12-13, with UTC in brackets. Newest status is at the top of each bug.

## Bug 1: the secrets check failed on GitHub (FIXED)

- **Status:** fixed at 21:24 (03:24 UTC), commit `00dd251`, passed in the next manual run at 21:26 (03:26 UTC).
- **When it started:** the first pipeline run, started by hand at 21:23 (03:23 UTC), run 49205051672. The script was first committed at 21:18 (commit `28cc825`).
- **How we found out:** the run showed a red X on "Secrets check" with "exit code 126". We read the failed log (`gh run view --log-failed`): `./script/secrets-check: Permission denied`.
- **Cause:** the script was written on Windows, which does not save the "this file can run" flag. GitHub's Linux machine refused to run it.
- **Fix:** the workflow now runs it as `bash ./script/secrets-check`, and the flag is also set in git (`git update-index --chmod=+x`). Re-ran by hand: passed (run 49205338456).

## Bug 2: the pipeline did not start by itself (RESOLVED, cause not proven)

- **Status:** working at 21:34 (03:34 UTC). Pushes and pull requests now start the pipeline by themselves. We never changed a setting to fix it, so the exact cause is not proven (see below).
- **When it started:** from the first push at 21:18 (03:18 UTC). That push sent four branches at once. Later single-branch pushes (21:19, 21:22, 21:24) and the pull request opened at 21:20 also started nothing. GitHub showed zero runs until the first manual one at 21:23.
- **How we found out:** after pushing, `gh run list` and `gh pr checks` showed no runs and "no checks reported". Actions were switched on for the repo, GitHub's status page said all systems operational, and older repos on the account ran fine.
- **How we narrowed it down (21:33 to 21:34, 03:33 to 03:34 UTC; the other-login push was a few minutes earlier):**
  1. Pushed with the other saved login: still nothing, so the login was not the cause.
  2. Pushed a tiny throwaway workflow (`on: push`, one echo) on a new branch `ci-probe`: it ran at once. So the repo and Actions work.
  3. Pushed a copy of our full pipeline file on that branch: it ran too. So the pipeline file itself is valid.
  4. Pushed a new commit to `testing`: the pipeline ran. Then a new commit to `features` ran it for both the push and the pull request.
- **Most likely cause (unproven):** the repo was created, pushed to, and switched from private to public within a few minutes. The first four-branch push is known to be ignored by GitHub (it creates no push events when more than three branches are pushed at once), and the pushes right after the public switch seem to have been dropped too. Later pushes worked. We cannot confirm this from GitHub's side.
- **Fix:** none needed beyond waiting. The temporary `ci-probe` branch and its two probe workflows were deleted.
- **Lesson:** push the four branches in separate pushes, not one, and expect a few minutes of delay after switching a repo to public.

## Still to do
- `main` and `testing` still have Bug 1 until pull request 1 (the fix) is merged into `main` and `main` is copied to `testing`. The `testing` pipeline run at 21:34 failed for that reason (same "Permission denied" error). `production` got the same fix directly with this file.
