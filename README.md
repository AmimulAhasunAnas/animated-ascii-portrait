# ✨ Animated ASCII Portrait

Turn any photo into a **living portrait made of glowing ASCII characters**: it breathes,
blinks, follows your cursor with its eyes, and its hair blows in the wind, strand by strand.

**Live site:** https://amimulahasunanas.github.io/animated-ascii-portrait/

Plain HTML + CSS + JavaScript on a `<canvas>`. No libraries, no build step, no server.
**Your photo never leaves your browser** — uploads are processed locally and remembered
only in your own browser storage.

Based on [aiwithaarzoo/animated-ASCII-portrait](https://github.com/aiwithaarzoo/animated-ASCII-portrait)
(MIT). This version adds a persistent **Change photo** button, browser-local saving of your
photo and eye set-up, a Reset to the default portrait, and a Content-Security-Policy.

## Use it

1. Open the live site. It starts with the default portrait, already alive.
2. Click **Change photo** (top right) or drop any photo onto the page.
3. Press **`C`**, then click the eye on the left of the screen, the eye on the right,
   and the bottom of the chin. Blinking and eye-tracking switch on — and the set-up
   is saved in your browser for next time.
4. **Reset** returns to the default portrait and forgets your saved photo.

Best results: head-and-shoulders framing, even light, a plain light background or a
transparent cut-out. Around 700–1200 px wide is plenty.

## Controls

| Do this | What happens |
| --- | --- |
| Move the mouse | Ripples and a soft spotlight follow; the eyes follow you |
| Click / tap | A ripple spreads through the portrait |
| `C` | Set-up: click eyes and chin (saved in your browser) |
| `D` | Show the photo and settings as green shapes |
| `T` | Dark theme ↔ paper theme |
| `S` | Save the current frame as a PNG |
| `R` | Replay the reveal |
| Drop a photo | Load a different photo instantly |

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page |
| `style.css` | Layout, welcome screen, toolbar |
| `animated-ascii.js` | Photo → characters, animation, interaction |
| `portrait.js` | Fallback settings, no photo |
| `my-portrait.js` | The default portrait (photo + calibrated settings), committed on purpose |
| `tools/embed-photo.js` | Bakes a photo into `my-portrait.js`: `node tools/embed-photo.js my-photo.jpg` |

## How it works

1. The photo is drawn onto a tiny hidden canvas, one pixel per character.
2. Each pixel's brightness picks a character from ` .:-~=+*?!7%8@0`, coloured with the
   photo's own colour, with a blurred copy on top for glow.
3. The background is removed and edge characters fade out, so there is no visible border.
4. Every frame adds breathing, hair-in-wind, cursor and ripple offsets; eye characters
   move the pupils and close the lids.

## License

MIT — see [LICENSE](LICENSE). Original work © aiwithaarzoo; free to use, change and share.
