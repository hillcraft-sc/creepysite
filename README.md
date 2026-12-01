# The House

A silly little project. It's a test to see what Claude Code does when you give it this prompt:

> make a jump scare website that gets progressive scarier as you navigate it? it should be random and dynamic. It should have ambient sound you can turn on and off.

Nothing more than that, no design spec. Everything here is what it came up with, plus a couple of follow-up requests (a ghost cursor, a fake "camera" moment, and scarier faces).

**Try it:** https://hillcraft-sc.github.io/creepysite/

> **Content warning:** sudden loud noises, flashing and flickering images, and frightening faces. Not for anyone sensitive to those. Best in the dark with headphones, and only if you enjoy being startled.

## Feel free to contribute
If you want to add to this and see how crazy it can get, please throw your best, weirdest ideas at it 🙃

## What it does

- Click through procedurally generated rooms. Each door raises a hidden dread level, and the text, door labels and lighting get more hostile as it climbs.
- Random scares fire on a timer that gets shorter the deeper you go: flickering lights, whispers, watching eyes, shadow figures, glitches, blackouts, text takeovers, and jump-scare faces.
- A flashlight follows your cursor, and the darkness closes in over time.
- A ghost cursor that mirrors, stalks, or even clicks doors for you.
- A fake security-camera feed. It's drawn on the page. The site never asks for or uses your real camera.
- Jump scares use the images in `images/`. They're unlocked as dread rises, so the milder faces show up first and the monsters only appear deep in. If the images can't load, it falls back to faces drawn from code.
- Ambient sound (drone, wind, heartbeat, creaks) with an on/off toggle in the top right. All audio is synthesized in the browser with the Web Audio API, including the screams that go with each face (a high shriek, a wail, or a monster growl).
- There's an ending, if you can get there.

## Running it

It's one `index.html` plus the `images/` folder, with no dependencies, no build step and no audio files (the sound is synthesized). Open it in a browser, either from the Pages link above or by cloning the repo and double-clicking `index.html`. Keep the `images/` folder next to it.

Browsers block audio until you interact with the page, so sound starts when you click **Enter**.

## Notes

This is a toy and an experiment, not a polished product. Expect rough edges.

The site was originally all code (the first faces were drawn on a canvas); the `images/` folder was added afterwards. Full-size originals are git-ignored and the site uses the optimized `.webp` copies.
