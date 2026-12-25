# Development ideas — AUDIO.Reverb

These are directions that the code shows. They are not a plan. Plans live only in the root `roadmap.htm`.

- **A pointer is reversible.** Add an `index.html` here and point `app` at it. Then the feature has its own page. The README says why it has none now: the Sampler builds one bundle and its tests gate that bundle.
- **The deep link is the module boundary.** `OA_DEEP_LINKS` gives each tile a stable name for a view. No panel learns about URLs, because the link code only sends events.
- **The feature itself.** Each room is drawn from the settings and then kept (`oaReverb.js`). Drawing on the main thread costs milliseconds and can cause a dropout.
- **Source of the feature.** `AUDIO.Sampler/libControl/Effects/Reverb/`: `oaReverb.js`, `oaReverbPrograms.js`, `VarcRemote.jsx`.
