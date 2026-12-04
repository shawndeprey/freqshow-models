# freqshow-models

Model files that [FreqShow](https://github.com/shawndeprey/freqshow) downloads when a user turns on **Reference clips**
(an optional feature: short audio clips made from words, used only as targets for FreqShow's copy path). Nothing here
ships inside FreqShow; the app downloads from this repository's **Releases** after the user accepts the licence.

- `manifest.json`: the versions FreqShow can install (names, sizes, SHA-256, URLs). The app fetches this one file to
  learn whether a newer version exists.
- `NOTICE.txt`, `LICENSE-STABILITY-AI-COMMUNITY.md`, `LICENSE-GEMMA-TERMS-OF-USE.md`: the licences the files are
  redistributed under. Every release carries the same three files as assets.

## Stable Audio 3 Medium (provider `sa3-local`)

| | |
|---|---|
| Upstream | `stabilityai/stable-audio-3-medium` (Stability AI), the 1.5B diffusion transformer of Stable Audio 3 with the SAME-L autoencoder |
| Licence | Stability AI Community License (free under USD 1,000,000 annual revenue; Enterprise licence above). Text encoder: Gemma Terms of Use |
| Engine | [sa3.cpp](https://github.com/betweentwomidnights/sa3.cpp) (MIT), compiled into FreqShow's CLI |
| Format | GGUF; never quantised (one tier: the DiT, autoencoder and text encoder in half precision, F16; the conditioner in F32) |
| Audio | stereo, 44.1 kHz; 8 sampling steps, no guidance; clips up to 360 s |

Mirrored byte for byte, not converted here: the DiT, autoencoder and conditioner from the Hugging Face repository
`thepatch/stable-audio-3-medium-GGUF` at commit `380a7b25ba6b3b12563b01193227580a9ae7dac0`; the T5Gemma encoder and
vocabulary from `thepatch/t5gemma-b-b-ul2-GGUF` at commit `26caadf5cb1b6523370caff61f6a32337f46625e`.

| File | Bytes | SHA-256 |
|---|---:|---|
| `stable-audio-3-medium-dit-1.5B-v1.0-F16.gguf` (diffusion transformer) | 2,908,081,472 | `3f49edcbc724815339166323ca58a85bdb21215c5dee0237e396231b1c3ee50f` |
| `stable-audio-3-medium-same-l-v1.0-F16.gguf` (autoencoder) | 1,705,121,536 | `78d0592a7e1c6bce72d8177b2d291b820f6aafa4a428d5d61ada53286df1fc86` |
| `stable-audio-3-medium-conditioner-v1.0-F32.gguf` | 793,184 | `8482cc42559f665db517fd469e0dd073de36071ebbdbe0ef4d38b5392fe6c724` |
| `t5gemma-b-b-ul2-encoder-0.3B-v1.0-F16.gguf` (text encoder) | 563,243,808 | `26d7da5bdbe78b1bd11ac5e4b9b7a20ed43295bdd9eb3c1159b2cee004d9de43` |
| `t5gemma-b-b-ul2-v1.0-vocab.gguf` (tokenizer) | 13,838,496 | `d58ef75568789d5d394a67231c853803bd24778d136aa0d1990210bcdd485d32` |
| **Total** | **5,191,078,496 (5.2 GB)** | |

The DiT is over GitHub's 2 GiB limit per release asset, so the release carries it in two parts, `.001` and `.002`
(1,454,040,736 bytes each; SHA-256 `56ea1878...d385cf` and `5cf97881...f54917`, in full in `manifest.json`), which
joined in order are the file above. The manifest lists them under the file's `parts` (schema 2); FreqShow downloads
them into the one file, hashing each part as it streams.

Memory (measured on a Ryzen 7 5800X3D, CPU, one clip; FreqShow runs the model frugal: each part is loaded for its
stage and released):

| Clip length | Peak memory (frugal) | Wall time |
|---:|---:|---:|
| 4 s | 2.85 GiB | 25 s |
| 60 s | 3.14 GiB | 99 s |
| 120 s | 4.46 GiB | 209 s |
| 360 s | 9.73 GiB | 777 s |

Peak memory is max(2.85 GiB, 1.83 GiB + 22.5 MiB per clip second): the DiT's weights set a short clip's peak, the
autoencoder's decode a long one's. Keeping every part loaded (resident) peaked at 5.15 GiB for 4 s and 12.96 GiB
for 360 s.

### Releases

| Release | Version | Date | Notes |
|---|---|---|---|
| [sa3-medium-r1](https://github.com/shawndeprey/freqshow-models/releases/tag/sa3-medium-r1) | m1-f16 | 2026-12-03 | Stable Audio 3 Medium; files from the sa3.cpp maintainer's GGUF mirrors, hashed on arrival |

The earlier release `sa3-small-sfx-r1` (Stable Audio 3 small-sfx, versions r1-f16 and r1-f32) was deleted on
2026-12-03 when FreqShow moved to Medium.

## Updating

A new model version is a new release here plus one entry in `manifest.json`; FreqShow shows it as "update available"
and installs it on the user's click. An entry's `engine_min` names the engine format it needs, so a model that needs a
newer FreqShow is shown but not downloaded.
