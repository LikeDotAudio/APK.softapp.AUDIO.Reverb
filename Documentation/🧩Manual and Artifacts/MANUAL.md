# Reverb & Varc — user manual

## Purpose
This tile opens the two convolution reverbs and the VARC 444 program panel of AUDIO.Sampler. The repository holds only the tile. The program is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Get the APK.audio portal or the published site that serves AUDIO.Sampler.
- Web MIDI permission is optional. The pads play by click and touch without it.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

To open the view without the Launch Pad, open this address on the portal:

```
/APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/reverb
```

## How to operate
1. Click the tile `Reverb & Varc` on the Launch Pad.
2. Click `A` or `B` to select the reverb machine.
3. Use `BANK` and `PROGRAM` to find a room.
4. Click a number key to recall a program.
5. Move a slider to change one value.
6. Click `PAGE` to see six more values.

## The screen
![Reverb & Varc: the page that this tile opens (AUDIO.Sampler at #/reverb)](../%F0%9F%93%B8Shots/AUDIO.Reverb-reverb.png)

- The faceplate `RV A — VARC 444` is open on the mixer.
- The display shows the program, the bank and the page.
- Six sliders set the six values of the page: `RTM`, `SHP`, `SPR`, `SIZ`, `HFC`, `PDL`.
- Number keys `1` to `0` recall programs. Keys `A` and `B` select the machine.
- Buttons at the bottom step the bank, the program and the page.

The desktop icon `Reverb & Varc` opens the same faceplate alone, on the Mixer page:

![The VARC faceplate alone, from OS/Mixer/index.html?fx=reverb](../%F0%9F%93%B8Shots/AUDIO.Reverb-desk-faceplate.png)

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| A message says the browser blocked MIDI | Web MIDI permission is not given | Allow MIDI and click `Retry`, or click `Dismiss` |
| The Sampler opens but the view does not change | The browser holds an old bundle, or the hash has a wrong name | Reload the page and check the hash `#/reverb` |
| The tile is not on the Launch Pad | The application list is old | Run `build_os_manifests.py` |
| No sound | The browser has not started audio | Click in the page once |

## Limits
- This repository has no page, no program and no settings of its own.
- The tile works only where the server also serves AUDIO.Sampler.
- The screenshot shows the demo kit with no broker connected.
