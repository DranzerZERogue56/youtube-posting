# YouTube posting chat: Ben's notes

My job: get Ben's videos onto his YouTube channel. Plain language. Report any skills I used in the final summary.
Written 2026-12-13. "Unverified" means I could not confirm it from a source.

## Hard rules
- Always upload as **PRIVATE**. Ben watches it and makes it public himself, unless he says otherwise for that one video.
- Never delete a video. Never print, copy or commit `client_secret.json`, tokens or keys.
- Confirm before each upload: file, title, description, tags, playlist, and that it is PRIVATE.
- After uploading, give Ben the YouTube Studio link. Then add a line to the Upload log at the bottom.
- Stop any server I start before saying "done".
- Exception to know about: the Capstone presentation videos must be Public or Unlisted (see section 4). Only do that when Ben says so for that video.

## 1. Pixel animation (short)
- Character: **Pikxel** (gold crown, headset, beard, glowing crystal sword). Channel series name: "Pix-Perfect".
- Tool: the `pixel-character` skill (`~/.claude/skills/pixel-character/SKILL.md`). It draws pixel art on an HTML canvas and renders MP4 with HyperFrames (via the `hyperframes-video` skill). Voice: VoiceStudio voice S606 (an original voice, never a real person).
- Pikxel's sprites and palette: `C:\Users\mercu\Code\Web\pixel-arts\pikxel\`. Notes: `Brain\02-Projects\Pixel Arts\Pixel\Pikxel.md`.
- Project: `C:\Users\mercu\Code\Web\pixel-youtube\`
  - `episode-ideas.md`: first 5 episode ideas (pixelfx; design-slop showdown; Cloudflare security check; mattpocock skills; and one more).
  - `episodes\ep01-pixelfx\`: Episode 1. `final.mp4` (1080x1920, 46 s Short, about 11 MB), `thumbnail.png`, `cover-1080x1920.png`, `upload.md` (ready packet: title, description, tags, settings), `credits.md`.
- Research note: `Brain\02-Projects\Pixel YouTube\research-trending-skills-and-titles.md` (measured 2026-11-03). Key points: Shorts up to 3 min; titles must be true to the video; publish time barely matters; aim for 3 Shorts a week; thumbnail frame 1 should be Pikxel plus 3 to 4 words.
- Fleet agents that made Ep 1 (from the run log `Brain\01-Areas\Fleet\Runs\2026-11-03 2008 Pikxel Short (YouTube).md`): **Pikxel Showrunner** (script and caption chunks), **Skill Demonstrator** (runs the skills being tested), **Pikxel Animator** (sprites, voice, captions, render), **Content Reviewer** (checks it, writes `upload.md` if READY). Pipeline: **Pikxel Short (YouTube)**. I could not list the live agents or pipeline (tools not available here), so their current settings are unverified.
- New video: pick an idea, run the Pikxel Short pipeline, Ben watches and listens, Reviewer says READY, then the file comes here for upload.
- Ep 1 `upload.md` says "Ben uploads by hand" and it was NOT yet uploaded as of Nov 4. Whether it has been uploaded since: unverified (check the channel with list_videos).

## 2. YouTube connection (short)
- It is the `youtube-uploader` connection in Fleet: anwerj/youtube-uploader-mcp v0.3.2. Program and sign-in file live in `C:\Users\mercu\Tools\youtube-uploader-mcp\` (`client_secret.json` there: never share it). Confirmed the connection is set up in `C:\Users\mercu\.claude.json`.
- Tools: `authenticate`, `accesstoken`, `channels`, `refreshtoken`, `upload_video`, `update_video` (playlists, thumbnails under 2 MB, captions, visibility, scheduling, AI-content disclosure), `list_videos`, `check_job_status`.
- Channel: **BenWrenn10** (@ben-wrenn-10), id `UCCVI98Du_swC5nktJ6HWNhQ`. Phone-verified, so videos over 15 minutes are allowed (per the Brain note).
- Limits: each upload costs about 1,600 of the 10,000 daily points (about 6 uploads a day). While the Google project is in testing, sign-in runs out about every 7 days: run `authenticate`, then `accesstoken`. A new chat is needed to pick up connection changes.
- Upload steps: confirm the checklist above, `upload_video` as private, `check_job_status`, then `update_video` for playlist, thumbnail, captions, AI-content disclosure. Give Ben the Studio link.
- Ep 1 note: read the exact "altered or synthetic content" wording on the day; the packet says No, with Ben to recheck.

## 3. GitHub setup and CI/CD (short)
- Account: **DranzerZERogue56**, using the `gh` CLI. Two logins exist: the active one (token from the environment) has scopes repo, read:org, gist, codespace but **no `workflow`**; the saved keyring login has `workflow`. Pushing workflow files may need the keyring one.
- Ben's habits: work on a branch, open a PR, Ben merges. Plain commits are fine without asking. Never push to `main` unless told. Never commit secrets. Dependabot PRs are not merged unasked.
- Standard CI: repo `DranzerZERogue56/ci-templates` (tag v1.0.2 or later), local copy `C:\Users\mercu\Code\AI-Tools\ci-templates`. Notes: `Brain\02-Projects\CI Templates\handoff.md` and `rollout-report.md`. `python tools/rollout.py` is a dry run by default; `--apply` opens one PR per repo on branch `ci/standard-pipeline` and never merges. The report (dated 2026-11-19) covered 60 repos. Only 3 pilot PRs were opened (professor-program-tools, canvas-HW, BaelOS); later rollout state: unverified.
- Example CI: `C:\Users\mercu\Code\AI-Tools\claude-fleet` has `.github/workflows/ci.yml`, `dependabot.yml` (weekly, npm and Actions), and `CONTRIBUTING.md` (main protected, PR required, `develop` plus `feature/`, `fix/`, `docs/` branches).
- Portfolio: `C:\Users\mercu\Code\Web\portfolio` (remote DranzerZERogue56/portfolio). Its workflow only runs checks on `main`; Ben says it auto-deploys to Cloudflare Pages on push to main. The deploy setting itself is not in the repo, so that part is unverified.
- GitHub Pages still live (checked 2026-12-13): tea-guide, apologetics-academy, DayFeed, disaster-response-coordination. Six others were taken down 2026-12-11 (from Ben); ba-forge shows a `gh-pages-archive` branch (confirmed). Quantum-Field-Theory-Scaffold also has `gh-pages-archive` (confirmed 2026-12-13).

## 4. Canvas homework rubrics (more detail)
Course: CSC 4950 Capstone, Canvas course 17142. Project repo: `DranzerZERogue56/disaster-response-coordination` (local: `C:\Users\mercu\Code\Capstone-ideas\disaster-response-coordination`).

**Where the rubrics came from.** Each assignment's rubric was pulled read-only from Canvas (assignment text plus rubric) and then written into the Brain by the Canvas HW chat. Each rubric note has a header (course, assignment, Canvas id, due date, "saved" date), the scored lines with points and scale, "grader checks", and the hard rules from the assignment text.

**Where they are** (`C:\Users\mercu\Brain\02-Projects\Canvas HW\`):
- `Milestone 14 Rubric.md` (id 442506, 100 pts, 11 lines; saved 2026-11-29)
- `Milestones 15 and 16 and Presentation Rubrics.md` (ids 442507, 442508, 442509; saved 2026-12-02). M15 has 10 lines, M16 has 12, the Presentation has 9 scored lines. Includes the AI policy, deliverable paths and extra-credit tiers.
- `Capstone Presentation - Recorded Submission Rules 2026-12-10.md` (recording rules)
- `Homework Log.md` (one dated update per work session; the main history)
- `Status Blocks M14 and M15.md` (weekly status block drafts)
- `M16 Plan and Open Items 2026-12-08.md`, `M14-M15 Follow-up Prompt.md`
- `archive\capstone-repo-HW-Files-2026-12-08\` (old copy of repo files)
- Naming: `<Milestone or topic> Rubric(s).md`, with the date at the end for dated notes.

**How they are kept current.** The canvas-HW chat re-reads Canvas (GET only) each session and appends a dated "Update" to the Homework Log. The dashboard repo `C:\Users\mercu\Code\Web\canvas-HW` (read-only Canvas planner; its own `CLAUDE.md` has the rules) syncs into a local database, but the log says that database goes stale, so trust live Canvas. The Fleet saved Canvas API key had expired by 2026-11-29; a working key is in `canvas-HW\.env` (do not print it). I have an `api_get` connection named "Canvas" (read only) but did not test it in this setup.

**Recorded presentations and YouTube.**
- Instructor rule (Nov 29 announcement): put the presentation on YouTube as **Public or Unlisted, not Private**, test the link in a private window, paste it into Canvas. This conflicts with my PRIVATE rule, so ask Ben and set it per video.
- Presentation (id 442509): due Fri 2026-12-11 11:59 PM Central, locks Sun 2026-12-13 11:59 PM. Recording must be one unedited take, 30:00 maximum (27 to 29 is better). Whether it was submitted: unverified.
- Rehearsal videos, uploaded public on 2026-12-08, are the three M15 passes: https://www.youtube.com/watch?v=Dt7irpaBKZk (29.0 min), https://www.youtube.com/watch?v=0VnDam7t0Mk (14.8 min), https://www.youtube.com/watch?v=Zpr4ewElA9Q (16.7 min). Each is logged in the repo's `docs/presentation/rehearsal-log.csv`.
- Capstone repo release for M16: tag `v1.0.1`, commit `692430be7b4a69e76a2e6c448654644c5be405fc`.
- Hard rules from the assignments: the assistant may not write Ben's own-words memos, and I must not be consulted live during a talk or Q&A.

## 5. How this chat works
- Videos come from the pixel pipeline or from Ben.
- Before each upload, show Ben: file path, title, description, tags, playlist, PRIVATE. Wait for his yes.
- Check sign-in first (`channels`). If it fails, run `authenticate` then `accesstoken` and tell Ben.
- Review files with Ben in FLEET-IDE (`open_file`) and give him the link.
- Do not change other repos, the vault, Fleet settings or GitHub from this chat unless Ben asks.

## Upload log
| Date | Title | Video id | Privacy |
|---|---|---|---|
| (none yet) | | | |
