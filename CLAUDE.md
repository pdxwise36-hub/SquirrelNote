# SquirrelNote

Drew's note-taking app.

## For Claude (read this first)
- This project is owned by **pdxwise36-hub** and is usually edited from the **Claude mobile app** (Code tab -> cloud session), often with **no computer turned on**. The code on GitHub is the single source of truth.
- Before changing anything, **read the README (if any) and the project files** (e.g. `package.json`) to learn the stack and how to build/run it. Do not assume - look.
- Keep changes **small and focused**, and explain what you changed in **plain, non-technical language** - the owner is not a developer.
- When you finish, put the change up for review (a pull request) so the owner can approve/merge it.

## How changes go live
The live site (squirrelnote.vercel.app) auto-deploys from this repo's `claude/note-app-integrations-iepd37` branch — it's both the repo's default branch and Vercel's configured production branch, so anything pushed or merged there goes live within a minute or two. No setup needed; this is already working.

The app itself (`squirrelnote.html`) is loaded by `public/index.html`, which is pinned to a specific commit via a `REF` variable near the top of its script. After any change to `squirrelnote.html`, bump `REF` to the new commit's short SHA in a follow-up commit — otherwise the live site keeps serving the old version even though the deploy "succeeded."

For review: open a short-lived feature branch, push it, and open a pull request into `claude/note-app-integrations-iepd37` rather than committing straight to it. Merging the PR is what ships the change live.

## Known issues / things to fix
- _(Add notes here over time. Tell a chat "add X to the CLAUDE.md" and it will.)_

## Style & preferences
- _(Add do's and don'ts here - tone, colors, fonts, things NOT to change.)_