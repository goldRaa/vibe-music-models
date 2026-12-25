# vibe-music-models

Offline [Whisper](https://github.com/ggml-org/whisper.cpp) model files for the
**Vibe Music (Neon Gate)** Android player (`goldRaa/vibe-music`). The app
downloads a model on demand (first use of AI lyrics generation), verifies its
SHA-256 against a hash pinned in the app, and then runs speech recognition
fully offline on the device. Audio never leaves the phone.

## Files (release `models-v1`)

| File | Size (bytes) | SHA-256 |
| --- | --- | --- |
| `ggml-small-q5_1.bin` | 190085487 | `ae85e4a935d7a567bd102fe55afc16bb595bdb618e11b2fc7591bc08120411bb` |
| `ggml-base.bin` | 147951465 | `60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe` |

These are unmodified copies of the same files from the upstream model
repository (Hugging Face, revision
`5359861c739e955e79d9a303bcbc70fb988958b1`):

- https://huggingface.co/ggerganov/whisper.cpp/resolve/5359861c739e955e79d9a303bcbc70fb988958b1/ggml-small-q5_1.bin
- https://huggingface.co/ggerganov/whisper.cpp/resolve/5359861c739e955e79d9a303bcbc70fb988958b1/ggml-base.bin

## License

The model weights are published by the upstream project under the **MIT
license** (see the model card at
https://huggingface.co/ggerganov/whisper.cpp). Redistribution of these exact
files in this repository is permitted under that license; keep the hashes
above unchanged when mirroring.

## App usage

The app tries this repository's release assets first and falls back to the
Hugging Face URLs above. A downloaded file is accepted only if its size and
SHA-256 match the values pinned in the app.
