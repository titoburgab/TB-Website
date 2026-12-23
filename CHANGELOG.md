# Changelog

## 2026-12-23

**Added**
- Your AI Engineer role at Astra-11 (2026) is on the resume, and "AI Engineer" is in the line under your name.
- The landing page now mentions AI Engineering under your name, AI Automation in the scrolling strip, and AI Engineer in the browser tab title.

**Changed**
- The Global Gate case study now uses the company name where it said "the client".
- The Mariachi replaces Cuatro as the first project on the landing page.
- On phones, the resume top bar has more space and the "Years" and "Projects" labels on the landing page are easier to read.
- Hard-to-read text on the NBCalories, NBC4, Bulla and AMYG case studies is stronger. Bright color blocks now carry dark text, and some colors are slightly deeper.

## 2026-12-21

**Changed**
- The Global Gate Consulting Web Design page is now a full case study of the website and platform, with a scrollable screenshot of the new homepage. The style guide page links to it.

## 2026-12-11

**Added**
- A new Motion & Broadcast project, The Mariachi, an AI-generated video. It has its own page with the video player, a description of how it was made (script, prompts, characters and edit by you, generated with Higgsfield Seedance 2.5), and a card image.

**Changed**
- The Mariachi is the first card on the Motion & Broadcast page. The other nine projects moved down and were renumbered, the project count now reads 10, and the "NN / 09" counters on their pages now read "NN / 10".
- The Mariachi card image is a lighter JPEG (about 0.4 MB instead of 3.8 MB), so the Motion page loads faster. The original PNG was moved to your Downloads folder.
- The Mariachi video was compressed from 12.9 MB to 6.5 MB with no visible loss in quality, so it starts playing sooner. The original file is still in your Downloads folder.
- On the new page, the small sidebar labels and tags are lighter so they are easier to read.
- Small text across the site (labels, tags, nav, timecodes, counters) was 7–10px and is now at least 11px, so it is easier to read.
- Dim gray text across the site (counters, footer text, labels, card numbers, tags) was too dark to read easily. It is now lighter, and the orange card numbers on the five category pages are brighter. Measured on every page, the number of low-contrast text items dropped from 559 to 86. The rest are inside the NBCalories and NBC4 case studies' own color schemes and were left as designed.
- The AMYG page now follows the same 11px minimum for small text, and its faintest white text is easier to read.

**Fixed**
- On phones, the header on the five category pages (UX & UI, Web, Motion, Brand, AI) overflowed and cut off the Brand and AI links. The header now wraps so the nav sits on its own row and every link shows.
- The Bulla page no longer overflows sideways on phones (its divider lines were wider than the screen).

**Removed**
- The unused "Protection Bypass for Automation" secret on the Vercel project was revoked. It was only created by the CLI setup and the public site did not use it.

## 2026-11-11

**Added**
- Two new UX & UI projects, Global Gate Consulting and Cuatro. Each has its own page showing the Style Guide and System Design screenshots, and each screenshot links to the live Figma site.
- A new Web Design project, the Global Gate Consulting website (globalgateconsulting.com), with its own page and a link to the live site.

**Changed**
- The new UX & UI projects are the first two cards on the UX & UI page. The Global Gate Consulting website is the first card on the Web Design page. The other projects moved down and were renumbered, and the "NN / 09" counters on their pages were updated to match.
- The Selected work section on the main page now features Cuatro (UX/UI) and the Global Gate Consulting website (Web Design).
- The Global Gate Consulting and Cuatro card images on the UX & UI page are cropped to the left so the headlines show.

**Removed**
- The Cox Media Group and News Radio cards from the UX & UI page.
- Moved the unused Cox Media Group and News Radio pages into a new `inactive/` folder, with their links updated so they still work. (Not committed yet.)
