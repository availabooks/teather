# Teather

Read `README.md` first for how Teather works, and `public/integrate.md` for the API that sites use.

<!-- ed-tech-family:start -->
## Project family

This project is one of several that work together. Its design docs are in `docs/` (start with `docs/design.md`); edit
them here, and a GitHub Action copies them to the `technology-learning-company/ed-tech-design` repo. That repo holds the map of every
project, copies of all their docs (`projects/<name>/`) and the specs they share.

- The developer's clone of ed-tech-design is at the path in the `ED_TECH_DESIGN` environment variable. If it isn't
  set, ask the developer; they can clone it with `gh repo clone technology-learning-company/ed-tech-design` and set the variable.
- Run `git pull` there before reading. Read its `README.md` before work that touches another project, and its
  `CONVENTIONS.md` before changing docs.
- Never edit its `projects/` folder; edit docs in their own repo.
- Link to other repos with GitHub URLs, never local paths. Don't assume any other repo is cloned.
<!-- ed-tech-family:end -->

## Commands

- `npm test`: unit tests
- `npm run typecheck`
- `npm run db:migrate:local`, then `npx wrangler pages dev --port 8788` for local development (`.dev.vars` is described in
  the README)
- Deploy: `npx wrangler pages deploy --project-name teather`

## Rules

- Keep `public/teather.js` and `public/integrate.md` in step. Live sites load `/v1/teather.js`, so changes to it must be
  backward compatible.
- Student data belongs in the student's Drive, never in D1. D1 holds only accounts, encrypted tokens, hashed session tokens
  and cached Drive ids.
- When a site's text in `src/sites.ts` changes, bump its `version` so students' READMEs are rewritten. Any new use of a
  student's data, such as an instructor reading it, must be explained there before it ships.
- Sites can read who signed in on their own server with `POST /api/token` (an Ed25519 JWT; public keys at
  `/.well-known/jwks.json`). Sign-in refuses Google accounts whose email isn't verified.
- A site's server can use a person's folder through `/api/server/...` only with a row in `site_grants`, which is
  written only by `/auth/callback` after a sign-in started from the explanation page (`/auth/start?grant=server`).
  Don't add any other way to create a grant. The site proves itself with a single-use JWT signed by a key in its
  `serverKeys` (private halves are the site's secrets, never in this repo).

## Sites that use Teather

**AvailaBooks** is the main one. Its platform app is the repo `availabooks/app`, and the reader-side synced-storage
script is `tools/system-files/dev/synced-storage.js` in `availabooks/book-tools`. If you have a local clone of either,
add it as an extra working directory in your own `.claude/settings.local.json` (not committed;
`permissions.additionalDirectories`); don't assume one exists. The AvailaBooks
workspace's `CLAUDE.md` maps its repos and describes how to deploy them in order.

## Ongoing design

`docs/design.md` is Teather's design doc. `docs/signed-scores.md`: scores that students keep in their own Drive but
can't forge, and that instructors can gather for a course.
