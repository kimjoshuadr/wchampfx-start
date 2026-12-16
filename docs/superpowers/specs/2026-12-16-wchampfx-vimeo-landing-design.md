# wchampfx.com bootcamp landing — design (approved 2026-12-16)

**Intent:** Serve the "Start here: Funded Prop Traders Bootcamp" page at wchampfx.com with the Vimeo training (https://vimeo.com/1227689641) locked: no skip, no rewind, loops, sound on, not interactable.

**Approaches:** (picked) Vimeo iframe + @vimeo/player JS + click-blocking overlay. Rejected: self-hosted MP4 (user wants Vimeo); Vimeo background=1 (paid-plan only).

**Player:**
- Iframe `https://player.vimeo.com/video/1227689641?autoplay=1&muted=1&loop=1&controls=0&keyboard=0&playsinline=1&dnt=1&title=0&byline=0&portrait=0` replaces the YouTube click-to-play; loads on page load.
- Transparent overlay over the iframe captures all pointer events; shows "🔊 Tap for sound". Tap → `player.setMuted(false)`, `setVolume(1)`, `play()`, label hides, overlay stays (still blocks clicks).
- Seek guard: track max watched time on `timeupdate`; on `seeked` to a time > max+1s or < max-1s (except loop restart near 0 after `ended`/near end), `setCurrentTime(max)`. On `pause` (not by loop) → `play()`.
- YouTube fallback link removed.
- Free Vimeo plan: controls may still render but are unclickable (overlay).

**Deploy:** repo `kimjoshuadr/wchampfx-start` (private), Dockerfile with nginx:alpine serving index.html, Coolify app `wchampfx:start` on `https://wchampfx.com,https://www.wchampfx.com`, project as other wchampfx apps.

**User to-do:** DNS `@` and `www` A → 178.105.229.60 (remove registrar forwarding); Vimeo embed allowlist wchampfx.com + www.
