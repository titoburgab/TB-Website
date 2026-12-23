# BLUEPRINT: TB_Webside (titoburga.app portfolio site)

_Last updated: 2026-12-23_

## 1. Working on
Maintain the portfolio site at **titoburga.app** (static HTML on Vercel project `tb-website`, auto-deployed from GitHub `main`). The latest work added the user's AI engineering role to the resume and landing page and featured The Mariachi on the landing page, so the site presents them as an AI engineer as well as a designer. All site changes are committed, pushed and live.

## 2. Where we are
- Done (2026-12-23; "live" means the served HTML was checked after the push):
  - **Resume:** "2026 · AI Engineer · Astra-11" at the top of Experience; role line is "Designer · Creative Director · AI Engineer"; more space in the phone top bar. (tested: desktop and phone screenshots, live)
  - **Landing page hero:** "Brand Identity, Broadcast & AI Engineering". (tested: 1440px and 390px, live)
  - **Landing page strip:** "AI Automation" added to both halves. (live in HTML; appearance untested)
  - **Tab title:** "Tito Burga — Creative Director & AI Engineer". (tested, live)
  - **Phone stats** ("Years", "Projects"): white with a dark shadow. (tested: screenshots at 390px and 320px, live in HTML)
  - **Landing page featured project:** The Mariachi replaces Cuatro. (tested: card screenshots at 1440px and 390px, live, image returns 200; the link was not clicked, untested)
- Done earlier: Global Gate case study live (`cd112b7`); The Mariachi page, 11px minimum text, contrast pass, Bulla and AMYG fixes; see Changes.
- In progress: nothing.
- Next step: nothing required. The user decides whether to commit this `BLUEPRINT.md` update.
- To check / report back:
  - `Tito-Burga-Resume.pdf` (local, git-ignored) was rebuilt on 2026-12-23 from `resume.html` with the new role. (tested: read the PDF)
  - Contrast fixes on the four case studies and the `CHANGELOG.md` entry are **uncommitted**, waiting for "commit and push".
  - Design hook flagged 10 items on `index.html` (glow shadows, cramped padding, wide tracking, label above heading, 5 more not reviewed). Existing design, left standing, nothing suppressed; user was told and did not ask for a review.
  - **Client name (Global Gate):** settled 2026-12-23. Asked about clearance, the user answered "Call it Global Gate Consulting project"; the name stays. User also approved the case study colors.
  - If the user adds another motion project, repeat the renumbering (see Lessons: "Adding a project to a category").
  - Untracked and deliberately not committed: `Documents/` and `brand_assets/global-gate-website/globalgateconsulting.com_.png` (anything committed gets published).
- Older optional items:
  1. Update the Global Gate thumbnail `ggWebCard.png` from the new homepage screenshot.
  2. Add screenshots of the tariff calculator / document review (no customer data) to the case study, if the user supplies them.
  3. Contrast: fixed on 2026-12-23 (uncommitted). The audit still reports NBC4 persona text (false positive: it sits on a blue gradient the script can't read) and decorative text on `index.html`.
  4. The impeccable hook still reports design opinions on `project-amyg.html`. Left as the page's own style.

## 3. Files in use
- `index.html`: landing page: hero, scrolling strip, featured projects, tab title (changed 2026-12-23)
- `resume.html`: resume page (changed 2026-12-23)
- `project-mariachi.html`, `brand_assets/The-Mariachi/`: project page and image now featured on the landing page (not changed)
- `project-cuatro.html`: no longer featured on the landing page; page itself untouched
- `project-global-gate-website.html`, `project-global-gate.html`: Global Gate case study and style guide (not changed)
- `serve.mjs`, `screenshot.mjs`: local server (port 3000 hardcoded) and screenshot script, 1440px only (not changed)
- `.env.local`: Vercel CLI token file, never copy it anywhere (not changed)
- `CLAUDE.md`: project rules, already points to this file (not changed)

## 4. Changes
### 2026-12-23
- Contrast (uncommitted): appended a "readability" CSS block to `project-nbcalories.html`, `project-nbc4.html`, `project-bulla.html`, `project-amyg.html` (dark text on bright fills, deeper text colors, darker NBC4 persona gradient, AMYG `--red-fill: #cc342c`). Added the `CHANGELOG.md` entry and rebuilt the resume PDF.
- `resume.html`: added AI Engineer / Astra-11 (2026) to Experience (`175158c`); added "AI Engineer" to the role line, placed last at the user's request, with `&nbsp;` inside each title; phone top bar spacing in the 640px query plus a 340px query (`2cd457e`).
- `index.html`: hero second line and "AI Automation" in the strip (`3288c6e`); tab title and brighter phone stat labels (`f000688`); The Mariachi replaces Cuatro as featured project 01, tag "Motion & Broadcast", `object-position: 55% 75%` (`23b8db0`).
- All five commits pushed on the user's "commit and push"; each checked on the live site with `curl --resolve`.

### 2026-12-21
- Rewrote `project-global-gate-website.html` as the full case study from `Documents/case-study-2026-12-21.md` (challenge, what was built, complexity, automations, numbers, process, outcome, lessons; role, timeline, stack in the sidebar). User chose this over a new page with an AI Automation card. Wording kept; only the first line of "The challenge" now names Global Gate.
- Added `ggHomeFull.jpg` (compressed from the user's screenshot with `sips`), shown in a fixed-height scroll frame with `tabindex="0"`.
- `project-global-gate.html`: added a "Case study" link. `CHANGELOG.md`: 2026-12-21 entry.
- No separate design doc or plan file was written for this one-page change. Commit `cd112b7`, pushed.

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
- [resolved] Resume role line split "Creative / Director" on phones: `&nbsp;` inside each title.
- [resolved] Resume top bar had almost no space between "Portfolio" and the name on phones; my first fix overflowed by 32px at 320px: added a `max-width: 340px` rule (overflow 0).
- [resolved] Told the user "Projects" was hidden behind the portrait on phones; wrong, the stats are above the photo (`z-index: 5`) and the gray label had low contrast. Made labels white with a dark shadow and corrected the statement.
- [resolved] Card screenshots showed the contact popup instead of the card: the capture style forced `opacity:1` on every element. Retaken overriding only `.reveal`.
- [resolved] Case study build script failed with `TypeError: expected str, bytes or os.PathLike object, not function`: a helper function `p()` overwrote the file-path variable `p`. Renamed the variable to `path` and reran; nothing had been written by the failed run.
- [resolved] Design hook `tight-leading` on the case study headline (line-height 1.25 on a `<p>`): changed the element to `<h2>`, kept the spacing.
- [resolved 2026-12-23, user asked] 86 text elements still fail contrast inside client case studies' own palettes (`project-nbcalories.html` 54, `project-nbc4.html` 23, `project-bulla.html` 7, `index.html` 1, `project-amyg.html` 1). Not fixed to avoid changing client designs.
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
### Don't force every element visible for a screenshot (2026-12-23)
- Tried: injecting `*{opacity:1!important;transform:none!important}` before capturing the landing page project card.
- Error / symptom: the screenshot showed the "Let's talk" contact popup over the card.
- Cause: the hidden popup became visible too.
- Fix: override only `.reveal`.
- Next time: on `index.html` use `.reveal{opacity:1!important;transform:none!important;transition:none!important}`.

### Check 320px and word wrapping after text or header edits (2026-12-23)
- Tried: adding a third title to the resume role line and spacing out the top bar.
- Error / symptom: "Creative Director" split across lines; 32px sideways overflow at 320px.
- Cause: little width on phones; `white-space: nowrap` stops the bar from shrinking.
- Fix: `&nbsp;` inside titles; tighter padding and letter spacing under 340px.
- Next time: `screenshot.mjs` is 1440px only, so write a temporary `_shot.mjs` in the project root for 390px and 320px, record `scrollWidth - innerWidth`, delete the script afterward.

### Check the cause before naming it (2026-12-23)
- Tried: reporting from one screenshot that the portrait covered the word "Projects".
- Error / symptom: wrong explanation given to the user.
- Cause: did not read the CSS; it was contrast, not stacking.
- Fix: read the `.hero-stats` rules, then corrected it.
- Next time: read the styles before explaining a visual bug.

### Don't reuse short variable names in one-off build scripts (2026-12-21)
- Tried: a Python script that rewrote a page, with `p` for the file path and later `def p(t)` for a paragraph helper.
- Error / symptom: `TypeError: expected str, bytes or os.PathLike object, not function` at `open(p,'w')`; the second file was not edited either.
- Cause: the function replaced the variable.
- Fix: renamed to `path`.
- Next time: descriptive names for paths; after a failed script, check `git diff --stat` before rerunning.

### Very tall screenshots on a project page (2026-12-21)
- Tried: using a 2742x14500, 12 MB full-page screenshot.
- Error / symptom: none; too heavy and too tall to place inline.
- Cause: full-page capture at 2x.
- Fix: `sips -s format jpeg -s formatOptions 78 --resampleWidth 1440 in.png --out out.jpg` (12 MB to 1.6 MB), shown in a `.shot-frame` with `overflow-y: auto`. Commit only the compressed copy.
- Next time: same recipe.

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
