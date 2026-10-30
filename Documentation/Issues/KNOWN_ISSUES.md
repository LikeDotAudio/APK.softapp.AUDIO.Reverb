# Known Issues & Task Tracking — AUDIO.Reverb

## 🔍 Active Issues & Edge Cases
* The page is empty: the Launch Pad entry opens a header over a blank viewport, because the working
  code is in `AUDIO.Sampler/libControl/Effects/Reverb/` and this page loads none of it.
* `index.html` links `../../APK:FrontEnd/styles/apkos.css`; no such file exists in the tree, so the
  request 404s and the page uses its inline styles.
