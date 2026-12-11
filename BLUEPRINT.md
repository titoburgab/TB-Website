# BLUEPRINT: TB_Webside (titoburga.app portfolio site)

_Last updated: 2026-12-11 (second checkpoint)_

## 1. Working on
Maintain the portfolio site at **titoburga.app** (static HTML on Vercel project `tb-website`, auto-deployed from GitHub `main`). This session added a new Motion & Broadcast project, **The Mariachi** (an AI-generated video), then cleaned up site-wide legibility: text under 11px, low-contrast gray text, a phone overflow on Bulla, and small AMYG text. Vercel/git housekeeping was also done. All of it is committed, pushed and live; nothing is mid-flight.

## 2. Where we are
- Done:
  - **The Mariachi project is live** (tested: requested from Vercel's edge, all 4 URLs returned 200; user confirmed they can see the site at https://www.titoburga.app/). Card 01 on `work-motion.html`, own page `project-mariachi.html`, same custom video player as Juntos Podemos. (tested)
  - **Renumbering** for the new first card: grid numbers 01-10, count "10 Projects", topbar counter on the 9 older motion pages "NN / 09" to "NN+1 / 10". (tested)
  - **Card image** 0.4 MB JPEG (was 3.8 MB PNG); **video** compressed 12.9 MB to 6.5 MB (H.264 CRF 25, 1280x720, 34 s, AAC 128k, faststart); frame compared, playback tested. (tested)
  - **Small text**: every `font-size` under 11px raised to 11px in all live HTML files, including `project-amyg.html` (done in a second pass; badges checked in screenshots: NEW, VIP, Most Popular, Official all fit). 0 declarations under 11px remain in live pages. (tested: grep + screenshots)
  - **Mobile header fix** on the 5 `work-*` pages (topbar wraps, nav on its own row at max-width 600px). Overflow 51px to 0. (tested)
  - **Contrast pass**: shared `--dim` gray `#555` changed to `#8a8a8a` (about 4.9:1 on #1C1C1C, 4.7:1 on #202020) in all pages that define it (including the 5 `work-*` pages and `resume.html`, which use aligned spacing `--dim:      #555;`); home page `--muted-dark` `#444444` to `#8a8a8a`; `.proj-num` card numbers on the 5 category pages `rgba(239,144,0,.5)` to `.85`; `.topbar-counter` `#555` to `#8a8a8a` on bulla/nbc4/nbcalories; bulla label `rgba(56,56,56,0.6)` to `0.78`; AMYG `--muted-dark` `rgba(255,255,255,0.26)` to `0.55`. Measured with a computed-contrast script over all 98 pages at 1440px: failing text elements 559 to 86, pages with failures 49 to 5. (tested)
  - **Bulla phone overflow fixed**: `.divider-line` `width: 404px` changed to `width: min(404px, 100%)`. Overflow check on all 98 pages at 1440px and 390px: none overflow. (tested)
  - **Vercel bypass secret revoked** (0 left); **resume PDF** `Tito-Burga-Resume.pdf` git-ignored (kept private). (tested)
  - Everything committed and pushed: `af655ba`, `cf64e4a`, `e8bbd43`, `7fc630e`, `9888cc2` (BLUEPRINT), `23248c4` (contrast, Bulla, AMYG, CHANGELOG). `git status` clean, 0 commits ahead of `origin/main` at the time of this checkpoint.
  - titoburga.app loads on the user's Mac (user confirmed), so the old DNS-filter problem is resolved.
- In progress: nothing.
- Next step: nothing required. Only optional, low-priority items remain:
  1. 86 text elements still fail contrast, all inside client case studies' own palettes: `project-nbcalories.html` (54; white on cyan, cyan on white), `project-nbc4.html` (23; light theme), `project-bulla.html` (7), `index.html` (1), `project-amyg.html` (1). Left as designed because fixing them would change the client designs. Needs a design decision per page.
  2. The impeccable hook still reports design opinions on `project-amyg.html` (colored glow shadow, small uppercase label above the hero headline). Not bugs; left as the page's own style.
- To check / report back:
  - If the user adds another motion project, repeat the renumbering (see Lessons: "Adding a project to a category").
  - The progress-bar orange glow in the video player was flagged by the hook as a "glow shadow"; left standing because it is the shared player pattern on every motion page.
  - `BLUEPRINT.md` itself was edited after the last push, so it shows as uncommitted until the user decides to commit it.

## 3. Files in use
- `project-mariachi.html`: The Mariachi project page, copied from `project-juntos.html` (new; has a `readyState` guard so the duration label does not stay 0:00)
- `brand_assets/The-Mariachi/The-Mariachi.mp4` and `.jpg`: compressed video and card/poster (new). Originals: `~/Downloads/The-Mariachi.mp4` (12.9 MB video) and `~/Downloads/The-Mariachi-original.png` (3.8 MB PNG).
- `work-motion.html`: Motion & Broadcast grid; new card 01, numbering, count, mobile header fix, card-number contrast (changed)
- The 9 older motion pages (`project-hyperlocal`, `-luis`, `-trust`, `-vegas-underwater`, `-first-alert`, `-8newsnow-5p`, `-before-sunrise`, `-all-access`, `-juntos`): topbar counter changed
- `work-ux-ui.html`, `work-web-design.html`, `work-brand.html`, `work-ai-automation.html`: mobile header wrap fix, `--dim` and card-number contrast (changed)
- `index.html`: `--muted-dark` lightened (changed)
- `project-bulla.html`: divider width cap (phone overflow), label and counter contrast (changed)
- `project-amyg.html`: all sub-11px text raised to 11px, `--muted-dark` alpha raised (changed)
- `project-nbc4.html`, `project-nbcalories.html`: top-bar counter gray only (changed)
- About 44 live pages: `--dim` color and 11px font sizes (changed)
- `CHANGELOG.md`: 2026-12-11 entry covering all of the above (changed)
- `.gitignore`: also ignores `Tito-Burga-Resume.pdf` (changed)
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
- Contrast pass (second round): `--dim` `#555` to `#8a8a8a` site-wide, home `--muted-dark` `#444444` to `#8a8a8a`, `.proj-num` color alpha `.5` to `.85` on the 5 category pages, bulla/nbc4/nbcalories `.topbar-counter` to `#8a8a8a`, bulla label alpha `0.6` to `0.78`, AMYG `--muted-dark` alpha `0.26` to `0.55`. Failing text elements 559 to 86.
- `project-bulla.html`: `.divider-line` `width: min(404px, 100%)` (fixes 7px sideways overflow at 390px).
- `project-amyg.html`: the previously skipped sub-11px text (7, 8, 9, 10px) raised to 11px.
- Added these to the 2026-12-11 `CHANGELOG.md` entry. Commit `23248c4`, pushed; Vercel auto-deployed.
- Commits (all pushed): `af655ba` Add The Mariachi to Motion & Broadcast; `cf64e4a` Compress The Mariachi video; `e8bbd43` Raise small text to 11px, fix mobile category headers; `7fc630e` Ignore resume PDF; `9888cc2` Update BLUEPRINT; `23248c4` Improve text contrast, fix Bulla mobile overflow, enlarge AMYG text.
- Vercel auto-deployed each push to production (Ready in about 15 s each); the user's Vercel screenshot showed production serving `cf64e4a` on www.titoburga.app and `tb-website-bice.vercel.app`.

### 2026-11-13
- Installed Vercel CLI locally: `npm install --save-dev vercel` (changes `package.json`, `package-lock.json`). Chosen so it lives on the ASTRA11-v1 drive, not the Mac system.
- User ran `vercel login`; `npx vercel link --yes --project tb-website` linked the folder (created `.vercel/repo.json`, `.env.local`, and appended `.vercel` / `.env*` to `.gitignore`).
- Ran `npx vercel --yes` (preview deploy only, no `--prod`). Verifying it with `vercel curl` added a "Protection Bypass for Automation" secret to project `tb-website` in Vercel; it stayed until revoked on 2026-12-11.
- No site/HTML code changed. Nothing committed or pushed.

## 5. Failures
- [open, deliberate] 86 text elements still fail contrast inside client case studies' own palettes (`project-nbcalories.html` 54, `project-nbc4.html` 23, `project-bulla.html` 7, `index.html` 1, `project-amyg.html` 1). Not fixed to avoid changing client designs.
- [resolved] Low-contrast gray (`--dim` `#555`, about 2.3:1) on about 44 pages: changed to `#8a8a8a` plus related fixes; 559 failing elements to 86 (see Changes).
- [resolved] `project-bulla.html` overflowed horizontally by 7px at 390px: `.divider-line` was a fixed 404px; now `min(404px, 100%)`.
- [resolved] `project-amyg.html` 7-10px text: raised to 11px after checking the badges in screenshots (VIP, Most Popular, NEW, Official fit; no clipping, no overflow).
- [resolved] First `--dim` sed missed 6 pages because their CSS uses aligned spacing (`--dim:      #555;`); the contrast audit exposed them (42 + 11 elements) and a second sed with `[[:space:]]+` fixed them.
- [resolved] My AMYG badge-area screenshots were blank or in the wrong place: the Puppeteer `clip` needs page coordinates (add `scrollX`/`scrollY`), and elements that fade in on scroll were invisible. Fixed by adding the scroll offset and injecting `*{opacity:1!important;transform:none!important}` for the capture only.
- [resolved] A memory file was first written to a wrongly spelled folder (`TB_Projects` with an underscore instead of the real `TB-Projects`); moved to the right memory folder and removed the stray folder.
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
### Measure contrast with a script, not by eye or by hook (2026-12-11)
- Tried: fixing the `#555` gray after the impeccable hook flagged about 20 pages.
- Error / symptom: the hook only shows the first few lines per file; a first sed missed pages whose CSS was spaced differently.
- Cause: the same variable is written several ways (`--dim:#555`, `--dim:      #555;`), and other pages use their own palettes.
- Fix: a Puppeteer script run from the project root (`import puppeteer from 'puppeteer'`) that opens every page at 1440px, walks all text elements, finds the effective background by walking up ancestors, composites alpha, and flags ratios under 4.5 (3 for large text). Run before and after; group failures by `color|background` to see which shared value causes most of them (here `rgb(85,85,85)` on `#1C1C1C` was 347 of 559).
- Next time: grep `--dim` with `[[:space:]]*`, then rerun the audit to catch misses. `#8a8a8a` is the lowest gray that passes on both `#1C1C1C` and `#202020`.

### Screenshot specific elements on long or animated pages (2026-12-11)
- Tried: Puppeteer `page.screenshot({clip})` around small badges on `project-amyg.html` (11,000px tall page).
- Error / symptom: clips showed the page hero, or a blank dark rectangle.
- Cause: `clip` is in page coordinates, not viewport coordinates; some sections fade in on scroll so they are invisible until revealed.
- Fix: add `scrollX`/`scrollY` to `getBoundingClientRect()`, and for the capture only inject `*{opacity:1!important;transform:none!important;animation:none!important;transition:none!important}`. Compare before/after by serving `git show HEAD:<file>` as a temp file and deleting it afterward.
- Next time: do it that way first; a full-page screenshot of a page that tall is not readable.

### Fixed-width elements break phones (2026-12-11)
- Tried: baseline overflow check found `project-bulla.html` 7px too wide at 390px.
- Error / symptom: horizontal scroll on phones.
- Cause: `.divider-line { width: 404px }` centered with `left: 50%`.
- Fix: `width: min(404px, 100%)`.
- Next time: when overflow is reported, list elements whose `getBoundingClientRect().right > innerWidth`; the culprit is usually a fixed pixel width. A table inside an `overflow-x: auto` wrapper is fine.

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
