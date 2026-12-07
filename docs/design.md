# Teather Design

Dec 7, 2026 · @Gove Allen

Teather lets free websites save each person's data (settings, notes, highlights, drafts, copies of work) in **that person's own Google Drive**. The person owns the data and can see it, and nobody pays for storage. A site adds one script and gets storage that works signed out and syncs after Google sign-in. It needs no backend, database or accounts of its own.

Code: this repo (GitHub: `availabooks/teather`). Its [README](https://github.com/availabooks/teather/blob/main/README.md) explains how it runs, and [`public/integrate.md`](https://github.com/availabooks/teather/blob/main/public/integrate.md) is the full guide for site builders and AI assistants (served at `/integrate.md`). This doc covers what Teather is for, the choices behind it, how it fits the other projects, and what is still open. Status as of December 2026.

## Where it runs

- **Site:** https://teather.technologylearningcompany.com, a Cloudflare Pages project (`teather`) with Pages Functions and D1. The old address, `teather.pages.dev`, serves the same project for sites that already load the script from it.
- **For people:** `/manage` shows each site's data and lets them remove it.
- **Registered sites:** Loomination (loomination.org), AvailaBooks (availabooks.com), and availabooks.org, including AvailaBooks' GitHub Pages betas.

## How it works

```
site ── teather.js ── popup ──> /auth/start ──> Google sign-in ──> /auth/callback
  │                                                   (encrypted refresh token kept in D1)
  └── /api/state, /api/files (session token) ──> Pages Functions ──> the person's Drive:
                                                                       Teather/
                                                                         README.md
                                                                         <site-host>/
                                                                           README.md
                                                                           state.json
                                                                           <other files>
```

- **Local first.** Values live in the browser's localStorage at once and sync to Drive about a second later once the person signs in. Before sign-in everything still works in that browser; on first sign-in it is uploaded.
- **Key-value items** (`Teather.get/set/remove/keys/all`) are kept in `state.json` as `{ key: { value, updatedAt } }`, merged key by key, newest wins. The same shape is used by AvailaBooks' synced storage and is the data model of the [User-Held Store Specification](https://github.com/technology-learning-company/ed-tech-design/blob/master/user-held-store-spec.md). Limits: 256 KB per value, 5 MB per site.
- **Files** (`Teather.files.put/get/list/remove`, `files.listDir`) need sign-in. Limit: 10 MB per file. Last write wins, or a site can use `ifUnmodifiedSince`.
- **One folder per site.** A site's session works only for its own folder.
- **READMEs.** Teather writes a `README.md` in the Teather folder and in each site's folder, from each site's text in `src/sites.ts`. It tells the person what the folder is for and how to remove it safely. When a site's text changes, its `version` is bumped so the READMEs are rewritten.

## Design choices

- **`drive.file` scope only.** Teather asks Google only for the files it creates, never the rest of the person's Drive.
- **No user data in Teather's database.** D1 holds only emails, encrypted Google refresh tokens, hashed session tokens and cached Drive ids. Student data belongs in the student's Drive, never in D1.
- **Sites are registered by hand.** Each site's origins, the text people see and any removal warnings are written into `src/sites.ts` by Teather's maintainer. A site can't add itself.
- **Every new use is explained first.** Any new use of a person's data, such as an instructor reading it, must be described in that site's text, and shown to people, before it ships.
- **Live sites load `/v1/teather.js`,** so changes to it must stay backward compatible, and `integrate.md` must stay in step with it.

## Sign-in and server access for sites

Two optional features let a site use Teather as more than storage:

- **Know who signed in** (Step 7 of the guide). A site's server can call `POST /api/token` for an Ed25519 JWT naming the signed-in person, checked against the public keys at `/.well-known/jwks.json`. Sign-in refuses Google accounts whose email isn't verified, and a site can pre-select the account (`loginHint`). This lets a site use Teather as its login.
- **Let a site's server use a person's folder** (Step 8). With the person's permission, a site's server can list, read, write and delete files in that person's site folder through `/api/server/users/:sub/...`. Permission is a row in `site_grants`, written only by `/auth/callback` after a sign-in that started from the explanation page (`/auth/start?grant=server`); there is no other way to create a grant, and the person can take it back. The site proves itself with a single-use JWT signed by a key listed in its `serverKeys`. AvailaBooks uses this so its server can keep readers' notes in their notes folder.

## How it fits the other projects

- **[User-Held Store Specification](https://github.com/technology-learning-company/ed-tech-design/blob/master/user-held-store-spec.md).** Teather is the planned second store, next to useMyCloud. To conform it needs a client interface over its existing library, per-site areas (it has them), share links, and export and import; files and AI are likely optional. A browser-library store over Google Drive is deliberately different from useMyCloud's hub, which tests that the core isn't one company's API.
- **[Free Study Tools](https://github.com/technology-learning-company/ed-tech-design/blob/master/free-study-tools.md).** Google sign-in through Teather stays, for now, as the second free option for AvailaBooks students, alongside a useMyCloud hub.
- **AvailaBooks.** The main site. Its platform app is the repo `availabooks/app`, and the reader's synced-storage script is `tools/system-files/dev/synced-storage.js` in `availabooks/book-tools`.
- **[Signed scores](signed-scores.md).** Design notes, not built: scores students keep in their Teather folder that they can't forge and instructors can gather.

## History

| Date | What changed |
| --- | --- |
| 4 Nov 2026 | Teather: student data in the student's own Google Drive; integration guide |
| 6 Nov | Manage page per site; sign-in for sites (identity tokens) and server access to a person's folder |
| 7–11 Nov | AvailaBooks' server keeps readers' notes in their folder; `loginHint`; move to teather.technologylearningcompany.com; My Data shows files in subfolders |
| 4–5 Dec | availabooks.org as a site, with its GitHub Pages betas; `files.listDir`; the profile refreshes at most daily |

## Open questions

- **Teather's role in the store specification.** Teather also signs people in and keeps records for sites. Does only its user-data part conform, and who maintains that work? (See User-Held Store Specification, Open questions.)
- **Timestamps.** Teather and AvailaBooks' synced storage use ISO strings for `updatedAt`; useMyCloud uses Unix seconds. The store specification's merge rule needs one form.
- **Signed scores.** Pull or push, where the signing key lives, and how it relates to AvailaBooks' own grades (see [teather-signed-scores.md](signed-scores.md)).
