# claude-skill-assets

Large files for Claude skills that do not fit into a skill ZIP. Skills download them from the releases of this repository.

## Releases

### `parakeet-tdt-0.6b-v3-int8`

Speech-to-text model for 25 European languages, including German and English, for [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

- Files: `encoder.int8.onnx`, `decoder.int8.onnx`, `joiner.int8.onnx`, `tokens.txt`, `SHA256SUMS`
- The files are not compressed, so they can be used right after download.
- Download: `https://github.com/SimonKapl/claude-skill-assets/releases/download/parakeet-tdt-0.6b-v3-int8/<file>`

## License and attribution

The Parakeet model is [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA, licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). The int8 ONNX export is from the [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) project (`sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8`). The files are unchanged.

See [NOTICE](NOTICE) for the full attribution. Each release also contains `NOTICE` and the original model card `MODEL_CARD.md`.

See [NOTICE](NOTICE) for the full attribution. Each release also contains `NOTICE` and the original model card `MODEL_CARD.md`.
