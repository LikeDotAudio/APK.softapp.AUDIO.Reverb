# Character — AUDIO.Reverb

## What it cares about
It cares about one home for the code. It is a tile, an address and a set of notes.

## Its voice
The description on the tile says what it is and is not:

> EVENT: REVERB & VARC — a pointer: this tile opens AUDIO.Sampler, the home of the convolution reverbs and the VARC program panel (it opens on #/reverb). Nothing is built in this repo.
> — `display.json:6`

The code that it opens speaks like this:

> Two machines. A comes up as the general-purpose hall, B as the long dark
> — `AUDIO.Sampler/libControl/Effects/Reverb/oaReverb.js:125`

> Drawing a response is a couple of million random numbers and an exp() every
> — `AUDIO.Sampler/libControl/Effects/Reverb/oaReverb.js:213`

> exactly what a dropout is made of.
> — `AUDIO.Sampler/libControl/Effects/Reverb/oaReverb.js:217`

## Odd choices
- There are two machines. `A` starts as a general hall and `B` as a long dark space. The pair is useful before you touch a slider.
- The tile gives a portal address (`APK:...`), not a relative path into a sibling repository.

## Scars
- A placeholder page lived here until 2026-10-30. It said "Not built here yet" and carried its own copy of the palette. The architecture audit removed it.
- Copies of Sampler components once sat in `src/`. PLAN-3324.01 removed them, because a copy that nothing loads drifts.
