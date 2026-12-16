# wchampfx Vimeo Landing Implementation Plan

> **For agentic workers:** Steps use checkbox (`- [ ]`) syntax.

**Goal:** Locked Vimeo player on the bootcamp page, deployed via Coolify at wchampfx.com.
**Architecture:** Single static `index.html` served by nginx in Docker; Coolify builds from GitHub.
**Tech Stack:** HTML/JS, @vimeo/player 2.24.0 from cdn.jsdelivr, nginx:alpine.
**Spec:** docs/superpowers/specs/2026-12-16-wchampfx-vimeo-landing-design.md

## Global Constraints
- Video id 1227689641. No YouTube references left in the video section/script.
- Do not change any other page content (copy, Typeform, images, UTM script, WhatsApp).

## Review Focus
- Mobile Safari: `playsinline` required, overlay tap must unmute.
- Loop restart must not be fought by the seek guard.
- Keyboard: arrow keys/space must not seek (keyboard=0, iframe tabindex=-1).
- Embed refused (domain not allowlisted) → page still renders.

### Task 1: Locked Vimeo player (worker A)
**Files:** Modify `index.html` (CSS block, line ~86-87 markup, `#play` click handler at ~134-141).
- [ ] Replace `#video` contents with the iframe from the spec + `<button class="unmute" id="unmute">🔊 Tap for sound</button>` overlay (absolute, inset 0, full cover, transparent bg, label centered-bottom). Remove `.vlink` anchor and `.play` styles/handler.
- [ ] Add `<script src="https://cdn.jsdelivr.net/npm/@vimeo/player@2.24.0/dist/player.min.js">` and the guard per spec.
- [ ] Verify: `grep -c youtube index.html` → 0; `grep -c 1227689641 index.html` ≥ 1.
- [ ] Commit `feat: locked vimeo player`.

### Task 2: Container (worker B)
**Files:** Create `Dockerfile`, `.dockerignore`.
- [ ] `FROM nginx:alpine`, `COPY index.html /usr/share/nginx/html/index.html`, EXPOSE 80.
- [ ] Verify: `docker build -t wchampfx-start . && docker run -d -p 8089:80 --name wcs wchampfx-start && curl -s localhost:8089 | grep -c 1227689641` ≥1; then `docker rm -f wcs`.
- [ ] Commit `chore: nginx dockerfile`.

### Task 3: Deploy (orchestrator)
- [ ] `gh repo create kimjoshuadr/wchampfx-start --private`, push main.
- [ ] Coolify API: create app (same project/source as wchampfx:1mil), domains, deploy, poll status.
- [ ] Chrome check on the Coolify URL.
