# Professional Certifications for Engineering Students

Workshop deck by Meriem & Hiba (part 1 and the closing slides 34–36) and Mohammed Youssef & Aymen (parts 2–4), ENSA Kénitra.
One self-contained file, `index.html`: it opens offline by double-click, 16:9, and the presenter moves
between checkpoints with the keyboard while the camera travels along one route map.

## Present it

1. Open `index.html` in Chrome or Edge (no internet or server needed; a USB stick is fine).
2. Press **F** for fullscreen.

| Key | Action |
|---|---|
| → ↓ Space PageDown | next checkpoint |
| ← ↑ Shift+Space PageUp | previous checkpoint |
| Home / End | first / last checkpoint |
| B or . | blackout |
| F | fullscreen |
| N | speaker notes panel (Meriem & Hiba's script) — for rehearsal |
| mouse wheel | scrub the camera along the route |

Open at a given slide: `index.html?stop=s21-ya08` (checkpoint names are `sNN-…`, NN = slide number).
Slides 3, 21 and 22 have two checkpoints: the verdicts appear on the second press (slide 3) and the quote
takes the stage with its logo (slides 21 and 22).

## Put it online with GitHub Pages

1. Create a repository and upload these files (drag them onto the GitHub page, then **Commit changes**).
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
3. After a minute the deck is live at `https://<your-user>.github.io/<repository>/`.

## Files

| File | What |
|---|---|
| `index.html` | the presentation (3.2 MB, everything embedded) |
| `NOTES.md` | speaker notes, verbatim from the PowerPoint |
| `CHANGES.md` | every change made to the content, and why |
| `source.zip` | the project that builds `index.html` (see below) |

## Rebuild from source

The deck was built with the `presentation-pipeline` Claude Code skill (Scrolline engine, Bang Motion art
direction, onetake continuity). To rebuild: install the `scrolline-deck` and `presentation-pipeline` skills in
`~/.claude/skills`, unzip `source.zip`, point `package.json`'s `scrolline` dependency at your
`scrolline-deck` folder, copy `tools/scrolline-patch/engine/*.js` over its `engine/` folder (fixes the layout
after a window resize or entering fullscreen), then `npm install`, `python tools/generate_deck.py`, `npm run build`
(and `npm run qa` for the Playwright checks). The slide content comes from `brief/content.json`, extracted
word for word from the two PowerPoint files.

## Credits and licences

- Portraits from Wikimedia Commons: His Majesty King Hassan II, 1983 (A1C Felicia L. Wilson, public domain) · Barack Obama
  (official White House photo by Pete Souza, public domain) · Steve Jobs, 2010 (Matthew Yohe, CC BY-SA 3.0) ·
  Jensen Huang, Stanford 2026 (Anders Eidesvik, CC BY 4.0) · Leonardo DiCaprio, 2010 (Siebbi, CC BY 3.0).
- CDG Capital logo (Wikimedia Commons, trademark of CDG Capital) · ENSA Kénitra logo and the other logos are
  their owners' trademarks · Book cover of *Emotional Intelligence* by Daniel Goleman (Bantam), shown to
  illustrate the cited book (Open Library).
- Fonts: Fraunces and Instrument Sans (SIL Open Font License).
- Software bundled in `index.html`: Scrolline engine (MIT, © gongnyang) · GSAP (GreenSock Standard "No
  Charge" License) · Lenis (MIT) · three.js (MIT) · node-qrcode (MIT).
