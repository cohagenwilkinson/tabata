# Tabata Timer

A 1920×1080 Tabata interval timer built for screen capture and projection.
One HTML file, no build step, no dependencies, no network calls.

![The timer mid-work-interval](docs/work.png)

Eight rounds of 20 seconds on / 10 seconds off is the default, but every
number is adjustable. The screen goes deep blue for work and near-black for
rest so the phase reads from the back of a room, the dial burns down one tick
per second, and each work interval can carry its own audio track.

---

## Quick start

Clone it and open `index.html` — that's the whole install.

```bash
git clone https://github.com/cohagenwilkinson/tabata.git
cd tabata
open index.html          # or: python3 -m http.server 8000
```

Press **S** for settings, **F** for fullscreen, **Space** to start.

Opening the file directly works in every current browser. Serving it over HTTP
is only worth it if you plan to link to it from somewhere else.

## Controls

| Key     | Does                                        |
| ------- | ------------------------------------------- |
| `Space` | Start, pause, resume                        |
| `S`     | Open settings                               |
| `Esc`   | Close settings, or reset when it's already closed |
| `F`     | Fullscreen                                  |
| `R`     | Reset to READY                              |
| `T`     | Play three seconds of round 1 to set levels |

The mouse cursor hides while the timer runs, so it stays out of a capture.

## Settings

![The settings panel](docs/settings.png)

Rest, work and rounds are free-form. The panel also toggles the set-progress
marks under the dial, the corner watermark, and the work audio — and shows how
many audio tracks it actually found before you commit to a take.

## Recording a run

The stage is a fixed 1920×1080 box scaled to fit whatever window it lands in,
so a capture is pixel-exact at 1080p and clean at any other size.

1. Set your intervals, press **Done**.
2. **F** for fullscreen.
3. Start your screen recorder.
4. **Space**.

After the last round it holds a **DONE** card for five seconds, which gives you
a tail to cut on.

## Configuration

Everything worth changing sits in one block at the top of the `<script>` in
`index.html`:

```js
// Where the work-interval tracks live. `n` is the round number, 1-based.
const TRACK_SRC = n => `audio/work-${n}.mp3`;

// Watermark shown bottom-right while the timer runs. '' for none.
const WATERMARK_SRC = 'images/bloom-growth-white.png';

// What the settings panel opens with.
const CFG = {
  rest:10, work:20, rounds:8, tail:5,
  showSet:true, watermark:true,
  audio:true, vol:0.9, lead:3,
};
```

`CFG` seeds the panel, so it's the only place defaults are written down.

### Colours

The palette is CSS custom properties in `:root`, one set per phase:

```css
--work-bg:#1F35C4;  --work-fg:#F5F2EA;  --work-accent:#FFD24A;
--rest-bg:#101319;  --rest-fg:#E4E0D6;  --rest-accent:#7C8AA0;
```

`bg` is the field, `fg` is the type and the unburnt dial, `accent` is the second
currently burning and the 3/2/1 cue.

### Watermark

Point `WATERMARK_SRC` at your own logo — bottom-right, 320px wide, fading in
while the timer runs. Set it to `''` to ship without one. If the file is
missing the timer notices and runs clean rather than showing a broken image,
and the settings checkbox switches it off for a single run without touching the
code.

**The logo currently in `images/` is Bloom Growth's.** Replace it before you
publish anything of your own — see [Licence](#licence).

### Work audio

Each round can play its own track, starting 3 seconds *before* the work interval
so a spoken "three, two, one" lands on the countdown and the music is already
running when the screen turns blue. Files go in `audio/` as `work-1.mp3`
through `work-N.mp3`.

Missing files are fine — the timer cycles whatever loaded, and runs silent if
there's nothing there at all. [`audio/README.md`](audio/README.md) covers how to
cut the lead-in.

## Using it in your own site

**As a static page.** Copy the whole folder into wherever your project serves
static files and link to it. Every path inside is relative, so it works at any
depth:

| Framework            | Drop the folder at | Reachable at |
| -------------------- | ------------------ | ------------ |
| Astro, Next, Vite, Nuxt, SvelteKit | `public/tabata/` | `/tabata/` |
| Jekyll, Hugo, plain Apache/nginx   | `tabata/`        | `/tabata/` |

No build integration, no dependency on your bundler, and nothing to keep in
sync with your framework version.

**As a route in your framework.** The page is a complete document, so the
cleanest route is a redirect or a link to the static copy above. If you'd rather
have it as a real component, copy the three blocks out of `index.html` — the
`<style>`, the markup from `<div id="fit">` to the end of `<div id="panel">`,
and the `<script>` — into your template, and update `TRACK_SRC` /
`WATERMARK_SRC` to absolute paths. In Astro the script needs `is:inline` so the
bundler leaves it alone.

**In an iframe.** It scales to whatever box it's given:

```html
<iframe src="/tabata/" width="1280" height="720" allow="fullscreen"></iframe>
```

Keyboard shortcuts need the iframe focused, so give it a click target if the
page around it is interactive.

## How it works

The run is a flat list of phases built up front — rest, work, rest, work, …,
then a `done` tail — each with an absolute start and end in seconds. A
`requestAnimationFrame` loop reads `performance.now()`, finds the phase the
clock is currently inside, and paints it. Nothing accumulates drift, because
nothing counts; every frame is derived from a single start timestamp. Pausing
just slides that timestamp forward by the length of the pause.

Audio is aligned the same way. Each work phase owns the window from
`start - lead` to `end`; crossing into it starts the track at the exact offset
the clock is already at, so the interval lands at 0:03 in the file with no
restart at the phase boundary. A media element's clock doesn't begin until
playback actually starts — about 100ms after `play()` — so the first frame that
reports real playback nudges `currentTime` back into alignment, still inside the
lead-in where it's inaudible.

Browsers won't play audio before a user gesture, so the click on **Done** and
the first **Space** both prime the audio elements.

## Browser support

Any current Chrome, Firefox, Safari or Edge. Nothing here needs a polyfill.
`prefers-reduced-motion` turns off the phase flash and the transitions.

## Licence

The code is MIT — see [LICENSE](LICENSE). Do what you like with it.

The assets are not blanket-MIT, and matter if you're publishing:

- **`images/bloom-growth-white.png`** is a trademark of Bloom Growth, included
  because this timer was built for their sessions. It is **not** licensed for
  your use. Point `WATERMARK_SRC` at your own logo, or set it to `''`.
- **`audio/work-*.mp3`** are original recordings, © Cohagen Wilkinson, shipped
  so the timer works on first clone. Swap in your own for anything you publish.
- **`fonts/`** are Archivo and IBM Plex Mono, both SIL OFL 1.1. The licences
  ship alongside them.
