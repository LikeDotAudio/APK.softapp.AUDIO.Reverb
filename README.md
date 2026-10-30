# AUDIO.Reverb

> 🌊 **Reverb & Varc** — a placeholder page in the APK.audio Softapps suite. It declares itself to
> the Launch Pad and draws an empty frame; the reverb a person plays through in the Sampler is real, and it lives in
> [`AUDIO.Sampler`](../AUDIO.Sampler/), not here.

---

## 🧩 Architectural Role
* **Family**: AUDIO — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Launch Pad group `Pipeline`, sub-group `01 · Event` (`display.json`), `kind: "web"`, `class: "execution"`
* **Pipeline Stage**: EVENT (the `01 · Event` sub-group)

---

## ⚙️ Repository Overview
An independent Git repository, registered as a submodule of APK.audio at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.Reverb`. It holds three things:

* `display.json` — the manifest the APK:OS Launch Pad reads (`id: "Reverb"`).
* `index.html` — a header ("Reverb & Varc") over an empty `#app-viewport`. It loads **no script**.
* `Documentation/` — this repository's notes.

### 📦 Where the code is
The working code is in `AUDIO.Sampler/libControl/Effects/Reverb/`:

  * `oaReverb.js` — two shared **convolution** reverbs for the whole kit — every voice has a dry path and a per-channel send; the tape delays feed them too. The 444V-style parameters (shape, spread, …) are drawn straight into the impulse response.
  * `oaReverbPrograms.js` — the bank/program library the units load by number.
  * `VarcRemote.jsx` — the VARC front panel: banks of programs, six sliders per page.

The Sampler's `build.mjs` compiles them into `dist/app.js` (all three files), `dist/fx.js` (the two engines) and `dist/gui.js` (the `VarcRemote` faceplate). Edit them there and run that
repository's `./build.sh`; nothing in this repository builds or loads them.

This repository never held source: its history is the initial commit, the template README, a restructure chore and the display.json path fix.

The display.json description ("impulse response DSP engine (oaReverb), room/hall/plate program library (oaReverbPrograms)") names the Sampler's files correctly; none of them is in this repository.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `APK:Softapps/AUDIO/AUDIO.Reverb/index.html` — served by the portal at
  `/APK:Softapps/AUDIO/AUDIO.Reverb/index.html`. It draws the header and nothing else.
* **Bus**: `display.json` declares `topic: "APK.audio/Gui/Display/Reverb"`. This repository publishes and subscribes to nothing.
* **Build / run / test**: none. It is static HTML; open `index.html` in a browser.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.AUDIO.Reverb.git (branch `main`)

---

## 🏛 Philosophy
What this repository does, and where it shows:

* **It declares itself and nothing else.** A folder with a `display.json` is an application the
  Launch Pad lists (Soft Apps law 1); this one's `index.html` has no `<script>`, so the entry is a
  name, an icon and a frame. — `display.json`, `index.html`
* **One home for the engine; a copy is a fork.** The DSP and the panel are kept once, in the
  Sampler, and reached from there by the Sampler's own page and by APK:OS's sound pages (which load
  `AUDIO.Sampler/dist/*.js`). This repository carries no second copy. — `../AUDIO.Sampler/libControl/Effects/Reverb/`,
  `../AUDIO.Sampler/build.mjs` (the `dist/fx.js` comment: "a copy is a fork")
* **Where it does not hold:** the page links `../../APK:FrontEnd/styles/apkos.css`, which resolves
  to `/APK:Softapps/APK:FrontEnd/styles/apkos.css` on the portal, and no `apkos.css` exists anywhere
  in the tree — the page draws with its inline `<style>` only. — `index.html`

---

## 📚 Documentation
See [`Documentation/README.md`](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
