# freqshow-models

Model files that [FreqShow](https://github.com/shawndeprey/freqshow) downloads when a user turns on **Reference clips**
(an optional feature: short audio clips made from words, used only as targets for FreqShow's copy path). Nothing here
ships inside FreqShow; the app downloads from this repository's **Releases** after the user accepts the licence.

- `manifest.json`: the versions FreqShow can install (names, sizes, SHA-256, URLs). The app fetches this one file to
  learn whether a newer version exists.
- `NOTICE.txt`, `LICENSE-STABILITY-AI-COMMUNITY.md`, `LICENSE-GEMMA-TERMS-OF-USE.md`: the licences the files are
  redistributed under. Every release carries the same three files as assets.

## Stable Audio 3 Small SFX (provider `sa3-local`)

| | |
|---|---|
| Upstream | `stabilityai/stable-audio-3-small-sfx` (Stability AI, released 2026-05-20), the sound-effects model of Stable Audio 3 |
| Licence | Stability AI Community License (free under USD 1,000,000 annual revenue; Enterprise licence above). Text encoder: Gemma Terms of Use |
| Engine | [sa3.cpp](https://github.com/betweentwomidnights/sa3.cpp) (MIT), compiled into FreqShow's CLI |
| Format | GGUF, converted with sa3.cpp's converter at the commit named per release; no quantised tier is offered (half or full precision only) |
| Audio | stereo, 44.1 kHz; 8 sampling steps, no guidance |

Two tiers. **Standard** keeps the diffusion model and the text encoder in half precision (F16) and the autoencoder in
full precision (F32). **Full** keeps every file in F32.

| File | Standard | Full |
|---|---|---|
| `stable-audio-3-small-sfx-dit-0.5B-v1.0-{F16,F32}.gguf` (diffusion transformer) | 919,265,984 B (F16) | 1,836,548,800 B (F32) |
| `stable-audio-3-small-sfx-same-s-v1.0-F32.gguf` (autoencoder) | 432,990,496 B | 432,990,496 B |
| `stable-audio-3-small-sfx-conditioner-v1.0-F32.gguf` | 793,184 B | 793,184 B |
| `t5gemma-b-b-ul2-encoder-0.3B-v1.0-{F16,F32}.gguf` (text encoder) | 563,243,808 B (F16) | 1,126,329,120 B (F32) |
| `t5gemma-b-b-ul2-v1.0-vocab.gguf` (tokenizer) | 13,838,496 B | 13,838,496 B |
| **Total** | **1.93 GB** | **3.41 GB** |

SHA-256 of every file, the upstream checkpoint's SHA-256 and the converter commit are recorded in each release's notes
and in `manifest.json` when the release is published.

### Releases

| Release | Version | Date | Notes |
|---|---|---|---|
| [sa3-small-sfx-r1](https://github.com/shawndeprey/freqshow-models/releases/tag/sa3-small-sfx-r1) | r1-f16 (Standard), r1-f32 (Full) | 2026-12-02 | first release; files from the sa3.cpp maintainer's GGUF mirrors, hashed on arrival |

## Updating

A new model version is a new release here plus one entry in `manifest.json`; FreqShow shows it as "update available"
and installs it on the user's click. An entry's `engine_min` names the engine format it needs, so a model that needs a
newer FreqShow is shown but not downloaded.
