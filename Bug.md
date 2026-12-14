# Bug log

Times are Central (UTC-6) on 2026-12-13, with UTC in brackets. Newest status is at the top of each bug.

## Bug 1: the secrets check failed on GitHub (FIXED)

- **Status:** fixed at 21:24 (03:24 UTC), commit `00dd251`, passed in the next manual run at 21:26 (03:26 UTC).
- **When it started:** the first pipeline run, started by hand at 21:23 (03:23 UTC), run 49205051672. The script was first committed at 21:18 (commit `28cc825`).
- **How we found out:** the run showed a red X on "Secrets check" with "exit code 126". We read the failed log (`gh run view --log-failed`): `./script/secrets-check: Permission denied`.
- **Cause:** the script was written on Windows, which does not save the "this file can run" flag. GitHub's Linux machine refused to run it.
- **Fix:** the workflow now runs it as `bash ./script/secrets-check`, and the flag is also set in git (`git update-index --chmod=+x`). Re-ran by hand: passed (run 49205338456).

## Bug 2: the pipeline does not start by itself (OPEN, being investigated)

- **Status:** open. The pipeline only runs when started by hand (`gh workflow run`).
- **When it started:** from the first push at 21:18 (03:18 UTC). That push sent four branches at once. Later single-branch pushes (21:19, 21:22, 21:24) and the pull request opened at 21:19 also started nothing. GitHub showed zero runs until the first manual one.
- **How we found out:** after pushing, `gh run list` and `gh pr checks` showed no runs and "no checks reported". Actions were switched on for the repo and for the account (older repos had runs), so it was not turned off.
- **Cause:** not known yet. See the notes below, which are updated as we learn more.
- **Fix:** not yet.

### Investigation notes
- (none yet)
