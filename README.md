# youtube-posting

Notes and setup for posting Ben's videos to YouTube (always uploaded as private first). No videos or keys live here.

## Branches
- `main`: the safe copy. Nothing is pushed to it directly; changes arrive by pull request.
- `production`: what is considered final. A push here runs the checks and makes a dated release.
- `features`: new work.
- `testing`: where work is tried before production.

Every push and pull request on all four branches runs the checks in `.github/workflows/pipeline.yml`.
