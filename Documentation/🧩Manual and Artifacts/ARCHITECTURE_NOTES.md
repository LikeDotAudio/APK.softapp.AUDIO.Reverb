# Architecture Notes & Technical Specs — AUDIO.Reverb

## 🛠 Technical Specifications & Integration
`index.html` is a static frame: a header and an empty `<main id="app-viewport">`. It loads no
script, opens no audio context and touches no bus. `display.json` declares the topic
`APK.audio/Gui/Display/Reverb`; nothing in this repository publishes or subscribes to it.

The engine and panel this entry is named for are `AUDIO.Sampler/libControl/Effects/Reverb/`, compiled by
that repository's `build.mjs` into `dist/app.js` (all three files), `dist/fx.js` (the two engines) and `dist/gui.js` (the `VarcRemote` faceplate).
