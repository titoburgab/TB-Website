# BLUEPRINT: TB_Webside (titoburga.app portfolio site)

_Last updated: 2026-12-11_

## 1. Working on
Maintain the portfolio site at **titoburga.app** (static HTML on Vercel project `tb-website`, auto-deployed from GitHub `main`). This session added a new Motion & Broadcast project, **The Mariachi** (an AI-generated video), then cleaned up site-wide legibility (text under 11px) and tidied Vercel/git housekeeping. The task is finished; nothing is mid-flight.

## 2. Where we are
- Done:
  - **The Mariachi project is live** (tested: requested from Vercel's edge, all 4 URLs returned 200; user confirmed they can see the site at https://www.titoburga.app/). It is card 01 on `work-motion.html`, with its own page `project-mariachi.html` and the same custom video player as Juntos Podemos. (tested)
  - **Renumbering** for the new first card: grid numbers 01-10, count "10 Projects", and the topbar counter on the 9 older motion pages changed from "NN / 09" to "NN+1 / 10". (tested, in screenshots)
  - **Card image** is a 0.4 MB JPEG (was 3.8 MB PNG). **Video** compressed 12.9 MB to 6.5 MB (H.264 CRF 25, 1280x720, 34 s, AAC 128k, faststart). Same frame compared before/after, looked identical; playback tested in headless Chrome (duration 0:34, no decode error). (tested)
  - **Small text**: every `font-size` under 11px (7, 8, 9, 9.5, 10px) raised to 11px in 48 live HTML files. `project-amyg.html` deliberately skipped (7-8px text inside a deck mockup). Horizontal-overflow check on all 98 pages at 1440px and 390px before/after: no new overflowing pages. (tested)
  - **Mobile header fix** on the 5 category pages (`work-ux-ui`, `work-web-design`, `work-motion`, `work-brand`, `work-ai-automation`): at max-width 600px the topbar now wraps and the nav takes its own row (it used to cut off Brand and AI). Overflow on those pages went 51px to 0. (tested, screenshot of work-motion at 390px)
  - **Vercel bypass secret revoked**: `npx vercel api /v1/projects/tb-website/protection-bypass -X PATCH` with a revoke body; afterwards `protectionBypass` is `{}` (0 secrets). (tested)
  - **Resume PDF** `Tito-Burga-Resume.pdf` added to `.gitignore` (kept private; nothing on the site links to it, `resume.html` prints from the browser). (tested: git no longer lists it)
  - Everything committed and pushed: `af655ba`, `cf64e4a`, `e8bbd43`, `7fc630e`. `git status` clean, 0 commits ahead of `origin/main`. Vercel production deployments for each push were Ready. (tested)
  - titoburga.app now loads on the user's Mac (user confirmed), so the old DNS-filter problem is resolved.
- In progress: nothing.
- Next step: nothing required. Optional cleanups, in rough priority order:
  1. Site-wide low-contrast text: the `--dim` gray `#555` on the `#1C1C1C` background (counters, footer text, card numbers, sidebar labels) fails WCAG AA (about 2.3:1). Flagged by the impeccable hook on about 20 pages. Fix would be one shared color change plus screenshots.
  2. `project-bulla.html` already overflows horizontally at 390px (existed before this session, untouched).
  3. `project-amyg.html` still has 7-8px text inside its deck mockup (skipped on purpose).
- To check / report back:
  - If the user adds another motion project, repeat the renumbering (see Lessons: "Adding a project to a category").
  - The progress-bar orange glow in the video player was flagged by the hook as a "glow shadow"; left standing on purpose because it is the shared player pattern on every motion page.

## 3. Files in use
- `project-mariachi.html`: The Mariachi project page, copied from `project-juntos.html` (new this session; contains a `readyState` guard so the duration label does not stay 0:00)
- `brand_assets/The-Mariachi/The-Mariachi.mp4` and `.jpg`: compressed video and card/poster image (new). The original 3.8 MB PNG is at `~/Downloads/The-Mariachi-original.png`; the original 12.9 MB video is at `~/Downloads/The-Mariachi.mp4`.
- `work-motion.html`: Motion & Broadcast grid; new card 01, numbering, count, mobile header fix (changed)
- `project-hyperlocal`, `project-luis`, `project-trust`, `project-vegas-underwater`, `project-first-alert`, `project-8newsnow-5p`, `project-before-sunrise`, `project-all-access`, `project-juntos` (`.html`): the 9 older motion pages; only the topbar counter changed (changed)
- `work-ux-ui.html`, `work-web-design.html`, `work-brand.html`, `work-ai-automation.html`: mobile header wrap fix (changed)
- 48 live HTML files (all but `project-amyg.html`): font sizes raised to 11px (changed)
- `CHANGELOG.md`: dated entry for 2026-12-11 (changed)
- `.gitignore`: now also ignores `Tito-Burga-Resume.pdf` (changed)
- `Tito-Burga-Resume.pdf`: user's local resume, git-ignored (not changed)
- `serve.mjs`, `screenshot.mjs`: local server (port 3000 hardcoded) and screenshot script (not changed)
- `package.json`, `package-lock.json`, `.vercel/repo.json`, `.env.local`: Vercel CLI setup from 2026-11-13 (not changed; `.env.local` holds a token, never copy it anywhere)
- `inactive/`: unused CMG and News Radio pages (not changed)
- `CLAUDE.md`: project rules (not changed; already points to this file)

## 4. Changes
### 2026-12-11
- Added The Mariachi: `project-mariachi.html`, `brand_assets/The-Mariachi/` (video + JPEG). User supplied the video and PNG; copy was written from what the user said (wrote script, generated prompts and characters, edited; made with Higgsfield Seedance 2.5) plus what is visible in the frame. Role shown as Writer, Prompt Designer, Character Design, Video Editor. Editing software is not listed because the user did not name it.
- `work-motion.html`: new first card, renumbered cards to 01-10, count 09 to 10. Topbar counters on the 9 older motion pages changed to NN / 10.
- Replaced the 3.8 MB card PNG with a 0.4 MB JPEG; re-encoded the video 12.9 MB to 6.5 MB with ffmpeg (installed via `ffmpeg-static` in the session scratch folder, not in the project).
- New page: sidebar labels and tags use `--muted` instead of `--dim` for contrast.
- Site-wide: `font-size` under 11px raised to 11px in 48 files; `project-amyg.html` excluded.
- Added a wrap rule in the max-width 600px media query of the 5 `work-*` pages so the topbar nav sits on its own row.
- Revoked the Vercel "Protection Bypass for Automation" secret (the 2026-11-13 CLI setup had created it).
- Added `Tito-Burga-Resume.pdf` to `.gitignore`.
- Commits (all pushed): `af655ba` Add The Mariachi to Motion & Broadcast; `cf64e4a` Compress The Mariachi video; `e8bbd43` Raise small text to 11px, fix mobile category headers; `7fc630e` Ignore resume PDF.
- Vercel auto-deployed each push to production (Ready in about 15 s each); the user's Vercel screenshot showed production serving `cf64e4a` on www.titoburga.app and `tb-website-bice.vercel.app`.

### 2026-11-13
- Installed Vercel CLI locally: `npm install --save-dev vercel` (changes `package.json`, `package-lock.json`). Chosen so it lives on the ASTRA11-v1 drive, not the Mac system.
- User ran `vercel login`; `npx vercel link --yes --project tb-website` linked the folder (created `.vercel/repo.json`, `.env.local`, and appended `.vercel` / `.env*` to `.gitignore`).
- Ran `npx vercel --yes` (preview deploy only, no `--prod`). Verifying it with `vercel curl` added a "Protection Bypass for Automation" secret to project `tb-website` in Vercel; it stayed until revoked on 2026-12-11.
- No site/HTML code changed. Nothing committed or pushed.

## 5. Failures
- [open] Low-contrast text (`--dim` #555 on #1C1C1C) across about 20 pages, flagged by the impeccable hook as "attribution unknown" (pre-existing). Not fixed; needs one shared color decision.
- [open] `project-bulla.html` overflows horizontally at 390px wide. Existed in the baseline measurement before any change this session.
- [open, deliberate] `project-amyg.html` still has 7-8px text inside a deck mockup.
- [resolved] Port 3000 answered 404 for this site because another project's Next.js server (TB_Dashboard, PID found with `lsof -nP -iTCP:3000`) was running there. Left it alone; served this site with `python3 -m http.server 3001 --bind 127.0.0.1` instead, then stopped it.
- [resolved] Video player duration label stayed "0:00" although the video had loaded (34 s): the `loadedmetadata` event fired before the script attached its listener. Fixed in `project-mariachi.html` with `if (video.readyState >= 1) durationEl.textContent = fmt(video.duration);`. The same pattern exists on the older player pages and was not changed.
- [resolved] First bulk font-size `sed` did nothing: `sed ... $FILES` in zsh passed one long string ("File name too long"), and the "after" overflow measurement was therefore identical to the baseline. Redone with `grep -l ... | xargs sed -i '' -E ...`; 48 files changed.
- [resolved] Font bump to 11px widened the already-broken mobile header on the 5 `work-*` pages (overflow 51px to 77px). Fixed by letting the topbar wrap (overflow now 0).
- [resolved] `ffprobe` / `ffmpeg` / `brew` not installed. Installed `ffmpeg-static` with npm in the session scratch folder.
- [resolved] Puppeteer script run from the scratch folder could not import `puppeteer`. Ran copies from the project root and deleted them afterward.
- [resolved] `npx vercel project protection --json` printed the bypass secret value (it is a JSON key) into the session output. Revoked the secret right after; later calls only printed a count.
- [resolved] Low contrast on `.sidebar-label` / `.sidebar-tag` of the new page (hook finding): switched to `--muted`.
- [resolved] titoburga.app did not load on the user's Mac network (Cisco Umbrella DNS filter on a brand-new domain). The user confirmed on 2026-12-11 that https://www.titoburga.app/ loads.
- [resolved] Vercel bypass secret left from the CLI setup: revoked 2026-12-11.
- [resolved] `vercel` command not found at session start: fixed by installing it as a project dev dependency and using `npx vercel`.
- [resolved] `.vercel/project.json` missing after `vercel link`: not an error. CLI 65.x writes `.vercel/repo.json` instead.
- [resolved] `curl` to DoH endpoints failed (exit 60 / 302 page): network is intercepting HTTPS; used `--resolve` to Vercel's IP instead.

## 6. Lessons
### Adding a project to a category (2026-12-11)
- Tried: adding The Mariachi as card 01 on Motion & Broadcast.
- Error / symptom: none, but a new first card breaks several things if only the card is added.
- Cause: the grid cards are numbered, `work-motion.html` shows a project count, and every project page has a `NN / 09` counter in its topbar (`<span class="topbar-cat">`). The counters are per category, so only that category's pages change.
- Fix: copy the closest project page (`project-juntos.html` for video projects), then update the new card, renumber the cards, update the count, and bump the counter on each page of that category. Put assets in `brand_assets/<name>/` and use a lightweight JPEG for the card (about 0.4 MB, not a 3.8 MB PNG).
- Next time: do all four together and check each page in a screenshot.

### zsh does not split unquoted variables (2026-12-11)
- Tried: `FILES=$(grep -l ...)` then `sed -i '' ... $FILES`.
- Error / symptom: `sed: ...: File name too long`; no file was changed, and a follow-up check that compared "after" to "before" looked fine because nothing had changed.
- Cause: in zsh an unquoted `$FILES` is one argument, not a list of words (unlike bash).
- Fix: pipe to `xargs`: `grep -l PATTERN *.html | xargs sed -i '' -E 's/old/new/g'`.
- Next time: after any bulk edit, confirm the file count with `git status --short | wc -l` before trusting a "no regressions" result.

### Check what is on port 3000 before starting the server (2026-12-11)
- Tried: `curl http://localhost:3000/work-motion.html`.
- Error / symptom: 404 for every page of this site.
- Cause: the user's TB_Dashboard Next.js dev server was already listening on 3000. `serve.mjs` hardcodes port 3000.
- Fix: left that process alone and ran `python3 -m http.server 3001 --bind 127.0.0.1` in the project root; `node screenshot.mjs http://localhost:3001/<page>` works with any URL.
- Next time: run `lsof -nP -iTCP:3000 -sTCP:LISTEN` and check the process's cwd (`lsof -a -p <pid> -d cwd`) before starting or killing anything.

### Bulk CSS changes: measure overflow before and after (2026-12-11)
- Tried: raising all font sizes under 11px to 11px across 48 files.
- Error / symptom: the 5 category pages overflowed more on 390px phones (51px to 77px) because their one-row header was already too wide.
- Cause: the header (back link, logo, 5 nav links) never fit on one row at phone width; bigger text exposed it.
- Fix: wrap the topbar in the max-width 600px media query and put `.topbar-nav` on its own row.
- Next time: run a baseline script that opens every page at 1440px and 390px and records `document.documentElement.scrollWidth - window.innerWidth`, then rerun after the change and diff. The script needs `import puppeteer from 'puppeteer'` and must run from the project root.

### Vercel bypass secret: read-only checks can leak it; revoke with the API command (2026-12-11)
- Tried: `npx vercel project protection --json` to see whether a bypass secret existed.
- Error / symptom: the secret value is the JSON key under `protectionBypass`, so printing the keys prints the secret.
- Cause: the CLI returns secrets as object keys.
- Fix: parse the output in a script that prints only a count; revoke with `npx vercel api /v1/projects/tb-website/protection-bypass -X PATCH --input <file>` where the file contains `{"revoke":{"secret":"<value>","regenerate":false}}`, and delete the file afterward. `vercel project protection` itself has no revoke command.
- Next time: never print that object; count keys only.

### Compressing video without ffmpeg installed (2026-12-11)
- Tried: `ffprobe`, `brew`.
- Error / symptom: command not found; no Homebrew on this Mac.
- Cause: not installed.
- Fix: `npm install ffmpeg-static` in the scratchpad (not the project), then `ffmpeg -i in.mp4 -c:v libx264 -preset slow -crf 25 -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart out.mp4`. Compare a frame from both (`-ss 15 -frames:v 1`) before replacing the original.
- Next time: reuse that recipe (about 50% smaller at 720p with no visible loss).

### Domain "not working" can be local DNS filtering (2026-11-13)
- Tried: dig against the local resolver, 8.8.8.8, 1.1.1.1 and Vercel's own nameservers.
- Error / symptom: every query returned 146.112.61.110 (Cisco Umbrella). `curl https://titoburga.app` returned nothing.
- Cause: network-level DNS filter on this Mac's network, probably blocking new `.app` domains. The sandbox here intercepts DNS even to external servers, so dig results from here are not proof of what the public sees.
- Fix: none needed on Vercel. Verify with `curl --resolve <domain>:443:76.76.21.21 https://<domain>` and the Vercel CLI (`domains inspect`, `dns ls`); test on cellular. Resolved: the user confirmed on 2026-12-11 that the site loads. Production check recipe: `curl -s --resolve www.titoburga.app:443:76.76.21.21 https://www.titoburga.app/<page>` and `npx vercel ls`.
- Next time: check Vercel's own view (CLI) and a different network before touching DNS records.

### Vercel CLI link file name (2026-11-13)
- Tried: `cat .vercel/project.json` after linking.
- Error / symptom: file not found.
- Cause: newer CLI uses `.vercel/repo.json`.
- Fix: check `ls -la .vercel`.
- Next time: confirm the link with `npx vercel project ls` / `ls .vercel`, not `project.json`.
