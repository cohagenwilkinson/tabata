# Work-interval audio

Drop files here and they play automatically — no code change needed.

```
audio/work-1.mp3   round 1
audio/work-2.mp3   round 2
...
audio/work-8.mp3   round 8
```

## Cut each file to lead-in + work

Every track carries a **3-second lead-in** before the work interval starts, so
at the default 20s work length each file is **23 seconds** long:

```
0:00 ────────── 0:03 ──────────────────────────── 0:23
     lead-in          work interval (screen turns blue here)
```

Playback starts 3 seconds before Work, during the tail of the rest countdown —
the same beats where the 3 / 2 / 1 cue is on screen — and the interval begins at
exactly 0:03 into the file. The track keeps running across that boundary without
a restart, and is cut off at the buzzer.

The lead-in is fixed at 3 seconds, to match how these files are cut. If you
re-cut them to a different lead, change `lead` in the `CFG` object in the
configuration block near the top of the script in `index.html`.

## The rest of it

- File numbers follow the **round**, not the position in the timeline, so
  `work-3.mp3` plays during the third work interval.
- Missing files are fine. The timer plays whatever loaded, cycling through the
  list. One `work-1.mp3` on its own repeats every round.
- More rounds than files works the same way: at 10 rounds with 8 files, rounds 9
  and 10 replay `work-1` and `work-2`. Add `work-9.mp3` / `work-10.mp3` to give
  them their own audio.
- With no files here at all, the timer runs silent — nothing breaks.
- The setup panel shows which files it found, and **Test round 1** plays the
  first track from 0:00 so you can hear the lead-in before you record.
- If rest is shorter than the lead-in, the file starts mid-lead-in so that Work
  still lands at the right point in the track.

## Format

`.mp3` is what the page requests. If you'd rather ship `.m4a`, `.ogg`, or
`.wav`, change the one line in the configuration block near the top of the
script in `index.html`:

```js
const TRACK_SRC = n => `audio/work-${n}.mp3`;
```

Keep the files small — they're fetched on page load, so a few hundred KB each
keeps the timer snappy. 128–192 kbps mono is plenty for a workout cue.

## Licence of the files shipped here

The eight tracks in this folder are original recordings, © Cohagen Wilkinson,
included so the timer works the moment you clone it. Replace them with your own
for anything you publish — see the `LICENSE` file at the root of the repo.
