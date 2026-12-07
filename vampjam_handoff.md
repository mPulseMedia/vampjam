# vampjam — handoff spec

The single doc a new model/thread reads to pick up **vampjam** and keep going. Read this
top to bottom, then open `vampjam_proj.html` (the live runbook) for the current focus.

---

## 0. Threads (newest first)

| thread | url | span |
|---|---|---|
| **vampjam_5** | (paste when started) | from 2026-12-07 |
| vampjam_bazaar (was vampjam_4) | https://claude.ai/cowork/cse_01P4sM9objEudusztebJAfcu | 2026-11-14 → 2026-12-07 |
| vampjam 2 | https://claude.ai/cowork/cse_01MDCMix3AG956ncJyT47KKx | earlier |

Aliases of this project's threads: vampjam_4 = vampjam_bazaar (renamed mid-thread).

---
## 1. What vampjam is

A web app for tagging moments ("highlights") in long jam-session audio recordings and
sharing them. One static HTML page per **session** (a recording). You play the audio,
"Tag the moment" drops a highlight at the current time, name it, and each highlight has a
share link that deep-links into the audio at that timestamp. Sessions are ~50 min to ~3 h.

- **Repo:** `github.com/mPulseMedia/vampjam`
- **Site:** `https://vampsf.com` (custom domain, DNS + CNAME live 8/14; `mpulsemedia.github.io/vampjam` redirects). Sync-worker CORS must include the vampsf origins.
- **Audio host:** Cloudflare R2, bucket `vampjam-audio`, public base
  `https://pub-33cfd8558d314eb58642c8550608850b.r2.dev`
- **Cloudflare account id:** `4b9c9adf79c3fb2d43be0ced2b2a8553`
- **Sync Worker (saves JSON to repo):** `https://vampjam-sync.crimson-dust-a18d.workers.dev/`
- **Local workspace:** `~/claude_cowork/vampjam` (a connected folder; edits land on the Mac)

---

## 2. File map

| File | Role |
|---|---|
| `YYYY_MM_DD_<name>.html` | one per session (e.g. `2026_08_07_sound_union.html`). Self-contained: inline CSS/JS + player + highlight list + the session drawer. |
| `YYYY_MM_DD_<name>.json` | that session's data: `{ audio:{label,url,kind}, tags:[…] }`. `DATA_PATH` is derived from the page filename at runtime. |
| `theme.js` | shared theme system (CSS-var themes: `minimal` default, `yellow`). Renders the theme switch into `#theme_switch_mount` (Admin only now). |
| `drawer.js` | shared session-drawer: reveal/close gestures, and it renders the session list **data-driven from `sessions.js`**. Also caches each session's duration + records `vampjam_last_session` in localStorage. |
| `sessions.js` | the session **manifest**: `window.VAMPJAM_SESSIONS = [{page,name,date,dur,count}…]`, oldest→newest. Drawer + index read this. Add a session = one line here. |
| `admin.html` | Admin page: the in-app **recorder**, the "add a session" steps, and the theme switch. Uses the yellow palette in `:root` but loads `theme.js` which overrides it. |
| `index.html` | tiny redirect → last-opened session (`vampjam_last_session`), else the newest in the manifest. |
| `cloudflare/r2_upload_worker.js` | standalone Cloudflare **Worker**: `POST` audio → puts it in R2 → returns the public URL. Needs deploy (see §7). |
| `functions/upload.js` | Pages-Function variant of the same (only if using a Pages project instead of a Worker). |
| `vampjam_proj.html` + `vampjam_proj_build.js` | the live **runbook** page (see §8) + its auto-reload build sidecar. |
| `prompt_log/prompt_log_lab_data.js` (+ `prompt_log_data.js`, `prompt_log.html`) | the prompt log (see §3). |

Audio files (`*.m4a`) are **gitignored** — audio lives on R2, not the repo. (Older sessions
still point at GitHub-release URLs; those are being migrated to R2.)

---

## 3. Conventions (follow these every prompt)

- **Codenames:** `snake_case`, 1–4 terms, base form (no plurals/-ing). Reuse existing roots.
  Applies to file names, page titles, function/var/id/class names, commit messages, prompt names.
- **Prompt log:** EVERY prompt gets one entry in the unified store
  `repo_public/prompt_log/prompt_log_data.js` (viewer `prompt_log.html`). Thread
  `vampjam_bazaar — 2026-11-14`; the `NEXT → NN` marker at the top of the thread reserves the
  next number so two threads never claim one. Oldest entry at the top, newest appended at the
  bottom; only the newest entry open. Entry body: the restate outline, `verbatim` (his exact
  words), and `<codename>_response` carrying the chat url. See skill_prompt_log.
- **Commits — never `git commit` or `git push` from the sandbox.** A launchd robot on the Mac
  (`auto_push_vampjam.sh`, WatchPaths, 15 s debounce) commits and pushes on its own. To set the
  message, write the codename to `vampjam/vampjam_admin/commit_msg.txt` (one line, overwrite)
  and wait ~70 s. repo_public has its own robot reading `repo_public/lab_admin/commit_msg.txt`.
- **asset_pin:** every HTML page must agree on the `?v=` for `drawer.js`, `sessions.js` and
  `site.css`. Bump all pages together or the drawer goes stale. `drawer.js` is at **v193**.
- **Direct feedback (`feedback_direct`):** lead with the outcome; say "not done" plainly, never
  soften a failure as "a snag"; flag status mismatches up front; say "I can't see X" when a file
  isn't connected instead of guessing.
- **Editing many session pages:** they're near-identical clones. Use a Python/bash loop with
  exact-string asserts across all 7 pages rather than editing one at a time. Validate inline JS
  with `node --check` after (extract `<script>` blocks; skip `src=` ones).

---

## 4. How a session works (data flow)

1. Page loads → `fetch_repo_data()` fetches `raw.githubusercontent.com/…/main/<page>.json`
   (raw, not Pages — Pages CDN lags 1–2 min). Sets `audio` + `tags`.
2. `resolve_url(audio)` returns `audio.url` (must be an absolute, playable URL — R2 or release).
3. Adding/renaming a highlight → `save_tags()` (localStorage) + `queue_save_data_to_repo()`
   (3 s debounce) → `POST` to the **sync Worker** which commits `<page>.json` to the repo.
4. A 15 s poll re-`fetch_repo_data()`s for cross-device updates.

**Critical rule already fixed — keep it:** on load/poll the page must **MERGE** repo tags with
local ones (keep any local tag whose id isn't in the repo yet), never blindly replace, or a
just-made highlight is wiped on reload before it round-trips. All 7 pages merge; localStorage is
the safety net. The poll is also guarded by `local_edits_in_progress()` (skip while a title is
focused, a save is pending/in-flight, or within 20 s of the last edit) and a change-signature
check so the list doesn't re-render (flash) when nothing changed.

---

## 5. UI / behavior spec (accumulated requests — honor all)

**Themes:** `minimal` (default, light) and `yellow`, via `theme.js` CSS vars. The theme switch
lives on **Admin** only (`#theme_switch_mount`); the theme applies site-wide via localStorage.

**Session drawer** (the top surface):
- Top-left control is a **caret** (chevron) that rotates when open — not a hamburger.
- Reveal: tap the caret, OR when the page is at rest at the very top, **pull down**; a swipe from
  below just scrolls and stops at the top. When open, **swipe up** to close. Shadows appear
  **only on the darker panel** (never on the white), and only when a list overflows.
- **Data-driven from `sessions.js`.** Order: Admin at top, then sessions **oldest→newest**
  (newest at the **bottom**), then a **New recording** row. Drawer opens **scrolled to the bottom**
  (newest); scroll up for older.
- Each session row: cassette line-icon + **"Name — Date"** (title format, ISO date) on the left;
  **duration + highlight count** on the right; a **share** button (copies the session URL).
  Admin uses a gear icon; New recording uses a plus icon. The **current** session's row is a
  light-blue highlight.

**Player + highlights:**
- Transport circles (−2m…+2m) grouped around the play button (centered on laptop, spread to the
  gutters on a phone). Labels are big-number / small-sign+unit.
- "Tag the moment" is comfortably sized (not full width). The playhead is a plain blue line, full
  row width, no glow.
- Highlight rows sit on a recessed panel **card**; row highlight is full-width **light blue**
  (accent family). Play button is a **bare blue triangle** (no gray square). Share = gray line
  share-arrow icon; delete = gray line X.
- Title interaction: single-tap = play, double-tap = edit (iOS keyboard raises reliably because
  the field is pre-unlocked on the first tap; the edit field background is **white**). Creating a
  moment focuses the title ready to type.
- One text size (17px) across list names, timestamps, session titles/dates, and the theme buttons.
- The Export/Import/Clear-tags footer buttons are **hidden** (kept in code, `display:none`) on the
  bazaar pages.

---

## 6. Sessions (manifest — `sessions.js`)

**The table below is stale — read `sessions.js` for the truth (14 entries as of 2026-12-07).**
Oldest→newest. `dur` seconds, `count` = highlights. Durations were probed via the browser player.

| page | name | date | dur | count | audio host |
|---|---|---|---|---|---|
| 2026_01_17_bazaar_cafe.html | Bazaar Cafe | 2026-01-17 | 3157 | 1 | **R2** |
| 2026_05_23_bazaar_cafe.html | Bazaar Cafe | 2026-05-23 | 10038 | 31 | release → move to R2 |
| 2026_05_30_sound_union.html | Sound Union | 2026-05-30 | 10375 | 15 | release → move to R2 |
| 2026_07_17_sound_union.html | Sound Union | 2026-07-17 | 10259 | 5 | release → move to R2 |
| 2026_07_24_sound_union.html | Sound Union | 2026-07-24 | 9868 | 10 | release → move to R2 |
| 2026_07_31_sound_union.html | Sound Union | 2026-07-31 | 10105 | 9 | release → move to R2 |
| 2026_08_07_sound_union.html | Sound Union | 2026-08-07 | 8776 | 24 | **R2** |

**Adding a session:** rename the audio no-spaces (e.g. `2026-01-17_bazaar_cafe.m4a`), upload to
R2, create `<page>.json` pointing at `pub-…r2.dev/<file>`, clone the newest same-type page and
fix `PAGE_ID` + `<title>` + the h1 date, and add one line to `sessions.js` (drawer/index update
automatically). Old flow cloned the drawer markup per page — no longer needed (drawer is
data-driven), but the static `<div class="jam_menu">` can stay as a fallback.

---

## 7. Recording (in progress — the current #next)

Goal: record in the browser and auto-upload to R2. Built, **not deployed**:
- `admin.html` has a "Record a jam" card (MediaRecorder — `.m4a` on iOS/Safari, `.webm` on
  Chrome which iOS can't play, so record on iPhone). On stop it previews and can `POST` the blob.
- `cloudflare/r2_upload_worker.js` is the upload endpoint. **User must:** create a plain Worker
  ("Start with Hello World", NOT the connect-to-Git flow — that fails on the existing repo name),
  paste the code, add R2 binding `BUCKET → vampjam-audio`, set vars `PUBLIC_BASE` (the r2.dev URL)
  + `UPLOAD_SECRET`, deploy, and give the worker URL. Then set `WORKER_UPLOAD_URL` + `UPLOAD_SECRET`
  near the top of the record script in `admin.html`. **Never handle the secret** — the user sets it.
- Then `session_autocreate` (#ready): after an upload, auto-build the session page + json.

---

## 8. The org runbook page (`vampjam_proj.html`)

The live companion page, cloned from `claude_cowork_org` and kept in sync with its presentation:
- Collapsible outline (click a node = toggle, double-click = subtree); click a label to **zoom**
  (hash `#1A`) with gray crumbs; **search** with a recent-searches dropdown; day/night toggle.
  Code blocks are **light in day mode**, collapse to ~3 lines and expand on click; copy buttons
  themed. `.tag` (gray suffix) is **hidden** here per the user's preference.
- **Auto-reload:** the page polls `vampjam_proj_build.js` every 2 s; when its `PAGE_BUILD` differs
  from the page's `const BUILD`, it counts down and reloads (state survives). **Every time you edit
  the page, bump `BUILD` in the page AND `PAGE_BUILD` in the sidecar together** or it won't reload.
- **`steer_rule`:** each build may set focus/search/open once (`STEER.focus`, `STEER.search`,
  `OPEN_ON_BUILD`) then the user's manual navigation wins. You may open/close nodes and change the
  focus to guide him — he's fine with that.
- **Markers = focus system:** `#next` (amber) = the single current focus · `#do` (salmon) = the
  **user** does it · `#ready` (blue) = **Claude** can do it on his say-so · `#done` (green).
- **Copy buttons:** `<button class="rowcopy">` copies the `pre` in a child `sc` node (used for the
  worker code, the git-push command, the DNS A-records).
- Runbook style (from `claude_cowork_org`): forward-looking; done work shrinks to a short status;
  give the user the zoom link (`file://…/vampjam_proj.html#1A`) when steering him to a task.

Sections now: **1 record_live**, **2 audio_home**, **3 interface** (done), **4 rebrand**, **5 notes**.

---

## 9. Current state / open work (as of 2026-12-07, end of vampjam_bazaar)

**Pages now live** (all on `https://vampsf.com/`): 17 session pages, `index.html`,
`session.html`, `admin.html`, `jam_about.html`, `jam_sms.html`, `visit_log.html`,
`favorites.html`, `record.html`, `signin.html`, `404.html`, `vampjam_proj.html`.

Built in the vampjam_bazaar thread, all live and verified:

- **meta_name_share** — `meta_stub_build.js` writes one tiny `<id>.html` per session carrying
  the session's `<title>` + og: tags, then redirects to `session.html?p=<id>`, so a texted link
  previews with the session name. **Run `node meta_stub_build.js` after adding any session.**
  `404.html` forwards any `<id>.html` that has no stub.
- **share_here** — `drawer.js` share buttons now keep `?p=<id>` (they used to copy the bare
  pathname and land people on no recording).
- **play_log** — anonymous per-browser play log. `drawer.js` writes `playlog_<visitid>.json`
  through the existing **sync worker** (no new Cloudflare setup). Read it at
  `https://vampsf.com/visit_log.html` (linked only from Admin, `noindex`): plays-per-day line
  chart + per-recording 30-day sparklines.
- **jam_about** — `https://vampsf.com/jam_about.html`, homepage-looking page explaining a vamp
  jam, one tagline ("Someone starts vamping, and we take off from there."), the 7-node SVG mark,
  and every recording linked. Linked only from Admin.
- **jam_sms** — `https://vampsf.com/jam_sms.html`, build 3 · code_gate. One row per person,
  first name folded into the message, tap to open Messages prefilled, "Copy the picture" for the
  flyer (an `sms:` link cannot carry an image). **Password 8764** (`vampjam_sms_ok` in
  localStorage). Ticks persist in `vampjam_sms_sent`.
- **home_row** — Home row in the drawer under Admin; `index.html?home=1` shows the list instead
  of redirecting.

**Open items** (each with how to verify):

1. **prompt_log behind** — `repo_public/prompt_log/prompt_log_data.js`, thread
   `vampjam_bazaar — 2026-11-14`, marker `NEXT → 47`. Entries 01–46 are written; the chat
   receipts from `meta_name_share` through `vocal_strip` (about 13 prompts) are not.
   Verify: open `prompt_log.html` and compare the last entry to this chat.
2. **vocal_strip** — Paul asked to strip the singing from
   `https://www.youtube.com/watch?v=QVeeq2FlYFE`. Held: need to know whose recording it is.
   If it is his, he sends the audio file; `demucs` installs from PyPI in the sandbox (no torch
   preinstalled, so allow a few minutes). If it is commercial, declined.
   Verify: ask him one line.
3. **Maricio** — the only person with a phone and no email who has not been texted.
   Verify: `jam_sms.html`, his row unticked.
4. **Eight "email" marks with no address** — in past jam blocks on the sheet. He said
   "3c = sent an sms, probably or talked with them". Left as-is pending his word.
5. **manners column removed** — during the sheet restructure the `manners` column was replaced
   by `replied`. Flagged in case he was using the old name.
6. **Standing offers not taken up** — merge the two Waystone session rows; rename
   `2026_11_14_soundunion.html` to the `sound_union` convention; the published Artifact
   `claude.ai/artifact/41NvEB96PoVovuvqPVkp8x` is a stale six-step version.

**Bazaar Open Jam — Jan 9, 2027, 3:00–6:30, Bazaar Cafe, 5927 California St., SF.**
Josh confirmed. The invite email went out (Paul sent it himself; 53-address Bcc). Flyer drawing
`1lDaTbnbb2vx-r4CtAYHSI_7Tc8iJDWHiqlwnzaAKMEQ` is updated; the exported card is
`vampjam/jam_2027_01_09.png` in the repo. Tracking sheet:
`https://docs.google.com/spreadsheets/d/1OJUx3xSqpD6_W_YQ9ubnlt6Z7sWOlRqRkTuf36vgAVM/edit`
— 70 people, six 4-column jam blocks, summary columns D–J (attended / replied / no-show / yes /
no / Never attended / plays), totals in row 2, basic filter anchored at row 3 so the totals row
never sorts, no merged cells.

---
## 10. Gotchas

- **Push:** sandbox git can't push; commit locally and hand the user the push command. Stale
  `.git/*.lock` from failed sandbox ops can stall the Mac auto-pusher; on the Mac,
  `rm -f .git/*.lock` clears it (zsh: use `find .git -name '*.lock' -delete` to avoid no-match errors).
- **iOS audio:** the reason audio is on R2 — GitHub releases/raw were unreliable on iPhone.
  New/moved audio goes to R2. GitHub-Pages-hosted audio is a stopgap only.
- **Verifying visually:** the sandbox can't reach the audio hosts (ffprobe fails) and `file://`
  gets forced to `https://` by the browser tool — but the user's **local files are the ones you
  edit**, so previewing usually means opening the live Pages URL or injecting CSS/JS onto it and
  screenshotting. Durations were gotten by loading each page's own `<audio>` player (detached
  `new Audio()` is blocked by the page CSP; the page player + `.load()` works).
- **Don't re-add the buttons the user hid**, and keep `.tag` hidden on the org page.

---

## 11. Pick-up checklist for the new thread

1. Read this file, then open `vampjam_proj.html` and look at `#next` (the focus).
2. Each prompt: do the work → add a `prompt_log_lab_data.js` entry (+ cp) → commit with a
   codename → give the push command → if you touched `vampjam_proj.html`, bump BUILD + sidecar.
3. When steering the user, put steps on the org page (he prefers that over chat) and hand him the
   `#…` zoom link. Use `#ready`/`#do` to split your work from his.
4. Respect his stylistic decisions (hidden tags, light code blocks, newest-at-bottom, gutters,
   card look) — they were hard-won; keep them and evolve nodes in place.

---

## 12. Mounts, mechanisms, and how to switch each off

**Mounts the new thread must ask for** (`device_request_folder_access` if missing):

- `~/claude_cowork/vampjam` — the site and its repo. Required.
- `~/claude_cowork/repo_public` — the hub page and the prompt log. Required.
- `~/claude_cowork/pauldrive_kit`, `~/claude_cowork/lab_repo` — only if a page needs the kit.

**Running mechanisms:**

| mechanism | what it does | switch off |
|---|---|---|
| `auto_push_vampjam.sh` (launchd, WatchPaths) | commits + pushes vampjam every ~15 s of quiet, message from `vampjam_admin/commit_msg.txt` | `launchctl bootout` its agent in `~/Library/LaunchAgents` |
| repo_public auto-push robot | same for repo_public, message from `lab_admin/commit_msg.txt` | same |
| `vampjam-sync` Worker | writes `<name>.json` and `playlog_*.json` into the repo with a PAT; origin-gated | Cloudflare dashboard → Workers → delete or disable |
| `vampjam-upload` Worker | R2 upload endpoint, binding `BUCKET` → `vampjam-audio` | same |
| `vampjam-auth` Worker | phone sign-in, read-only | same |
| page self-reload | `jam_about.html` and `vampjam_proj.html` poll their build sidecar and reload | remove the poll block |
| Chrome tab group | this project's group, per skill_tab_manage; order: admin, this chat, jam_about, visit_log, invites sheet | close the group |

**Sandbox limits worth knowing:** the sandbox has no network to `vampsf.com`,
`youtube.com` or `*.workers.dev` (egress proxy 403). `device_bash` has no network at all.
To check a live page, use Claude in Chrome. GitHub Pages lags 1–2 minutes after a push.
Gmail file-reference attachments cap at 25 total addresses, so a big Bcc goes in through the
Chrome compose UI, not `create_draft`.
