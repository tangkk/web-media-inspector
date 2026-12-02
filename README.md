# Web Media Inspector

A lightweight, local-first, open-source tool for listening, looping, inspecting, and transcribing music from video or audio — directly in the browser.

**Live demo:** https://tangkk.github.io/web-media-inspector/
**GitHub:** https://github.com/tangkk/web-media-inspector

> Slow it down. Loop it. EQ it. See it. Transcribe it.

Web Media Inspector is built for people who learn music by ear, transcribe performances, inspect phrases closely, and want a fast browser tool instead of a heavy DAW workflow.

Because it is **open source**, you can use it freely, inspect how it works, modify it for your own workflow, and host your own version if you want.

---

## Why this exists

When you are transcribing music, the hard part usually is not pressing play.
The hard part is:

- hearing the same short phrase enough times
- isolating what matters in a dense mix
- navigating precisely to attacks and note boundaries
- seeing pitch motion clearly enough to confirm what you think you heard

Web Media Inspector is designed to make that process feel quick and direct.

---

## What it does

### Core listening workflow

- load **local video or audio files** directly in the browser
- set **A/B loops** for short repeated listening
- **slow down playback** for hard passages
- **zoom into the waveform** for precise navigation
- **scrub quickly** through the material
- keep each playlist file's playhead, A/B loop, speed, and waveform zoom when switching files or restoring a session
- restore files through small browser file handles where supported; media files are not copied into IndexedDB

### EQ for hearing through the mix

- built-in EQ presets for instruments like:
  - Guitar
  - Bass
  - Saxophone
  - Piano
  - Vocal
  - Trumpet
  - Drums
- manual EQ adjustment with draggable points

### Transcription view

- transcribe the current **A/B loop** into a **piano-roll note view**
- hover notes to see **pitch names** clearly
- optionally choose a **key center** to show chromatic scale degrees instead of note names
- preview pitches by pressing / dragging in the piano-roll area
- horizontal scrolling for longer windows
- playback cursor that **automatically follows** inside the transcription panel
- seek while paused by clicking or dragging empty space, the time ruler, or the playhead in the transcription panel
- custom horizontal scrollbar for easier navigation

### Pitch range modes

- **Focus mode**
  - estimates the useful pitch range from note distribution
  - suppresses extreme outliers
  - gives a tighter, more readable default view
- **2 octave mode**
  - fixed compact range
  - useful when you want a consistent visual window

### Waveform interaction improvements

- dragging **A / B markers** takes priority when the pointer is actually on them
- **scrub** still works normally when you are not directly hitting A or B

---

## Why it is useful

This tool is especially helpful for:

- transcribing guitar lines from live videos
- following bass movement in dense arrangements
- checking vocal melody details
- inspecting piano voicings or horn phrases
- learning songs from downloaded clips or screen captures
- ear training with short repeated loops

It combines the things that matter most during transcription:

- repeat listening
- precise seeking
- waveform guidance
- playback speed control
- EQ emphasis
- note visualization

That combination makes it much easier to confirm:

- where a note starts
- where it ends
- whether you really heard the pitch correctly
- how a phrase moves over time

---

## What makes it different

Web Media Inspector is intentionally simple:

- **local-first** — your files stay in your browser
- **fast to open** — no account, no upload pipeline
- **focused** — built for transcription and close listening, not full production
- **open source** — transparent, hackable, and easy to extend

If you want a practical transcription helper rather than a full DAW, this is the point.

---

## Typical workflow

1. Open a local video or audio file
2. Find the phrase you want to study
3. Set an **A/B loop** around it
4. Slow playback if needed
5. Apply an EQ preset to highlight the target instrument
6. Zoom into the waveform for more precise navigation
7. Run **Transcribe A-B**
8. Switch between **Focus** and **2 octave** view if needed
9. Hover notes and loop until the phrase is clear enough to write down

---

## Notes

- This is a **listening and transcription tool**, not a DAW.
- EQ presets are practical listening aids, not mixing presets.
- The transcription panel is meant to help you inspect and confirm notes, not replace musical judgment.
- Short, relatively clean, single-instrument passages usually work best.

---

## Roadmap

### Split points inside an A-B loop (planned, not implemented)

Divide one A-B range into sub-ranges with split points `S1`, `S2`, … so the playhead loops inside a single sub-range (`[A,S1]`, `[S1,S2]`, …, `[Sn,B]`).

- **Model**: keep `loopState.start/end` as the outer A/B and add `splits` (sorted times between A and B), `activeSegment`, and `segmentLock`. A `getActiveLoopRange()` helper returns the current sub-range when locked, otherwise the full A-B.
- **Uses the sub-range**: loop wrap-around, play-from-start, `forceSeekToLoopStart`, the short audio loop, and transcription. A/B handle dragging and the A/B markers stay on the outer range.
- **Interaction**:
  - `S` button / `s` key adds a split at the playhead, inside A-B and at least a minimum gap from its neighbours.
  - Clicking a segment on the waveform activates it; `[` / `]` switch to the previous or next segment.
  - A lock toggle (`l`) switches between looping one segment and the whole A-B.
  - Split markers can be dragged between their neighbours; Alt-click removes one.
  - `Esc` clears A/B and all splits. Splits that end up outside A-B after dragging A or B are dropped.
- **Display**: thin labelled lines for `S1…Sn`, the active segment highlighted, and a status line such as `Looping S2 · 0:12 → 0:18 (2/4)`.
- **Persistence**: save `splits`, `activeSegment`, and `segmentLock` in the session snapshot, and drop invalid splits on restore.

---

## Local development

```bash
npm install
npm run dev
```

Then open the local Vite URL shown in the terminal.

To test from another device on the same Wi‑Fi:

```bash
npm run dev -- --host 0.0.0.0
```

Then open:

```text
http://<your-mac-lan-ip>:5173/web-media-inspector/
```

---

## Open source

Web Media Inspector is open source.

- Live demo: https://tangkk.github.io/web-media-inspector/
- Source code: https://github.com/tangkk/web-media-inspector

If this tool is useful to you, feel free to fork it, adapt it, and build your own transcription workflow on top of it.
