# NPU King Models

Pinned, hash-verified model backups for [NPU King](https://github.com/tehNate/npu-king)
and the CoCo on-device AI stack. Weights are stored as **GitHub Release assets**
(not in Git history) so they remain available even if the original upstream
repository is removed or rate-limited.

**Machine-readable catalog:** [`MANIFEST.json`](MANIFEST.json)
**Checksums:** [`SHA256SUMS`](SHA256SUMS) · Release tag: `models-v1`

## Qwen3.5-0.8B (text + optional vision)

Source: [`ggml-org/Qwen3.5-0.8B-GGUF`](https://huggingface.co/ggml-org/Qwen3.5-0.8B-GGUF)
(base model [`Qwen/Qwen3.5-0.8B`](https://huggingface.co/Qwen/Qwen3.5-0.8B)),
license **Apache-2.0** — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

| Role | File | Size (bytes) | SHA-256 | GitHub backup |
|---|---|---:|---|---|
| Text model (Q4_0) | `Qwen3.5-0.8B-Q4_0.gguf` | 563,036,064 | `57d1997790d1744fba5b40a7317df71ea5e2acee28c47e78f0cce39c0703f8cf` | [download](https://github.com/tehNate/npu-king-models/releases/download/models-v1/Qwen3.5-0.8B-Q4_0.gguf) |
| Vision projector (Q8_0, optional) | `mmproj-Qwen3.5-0.8B-Q8_0.gguf` | 115,923,616 | `6c956be1be0cedf25f0c0452c0ec3d084608a5207ffca064f28ced88ace4d84d` | [download](https://github.com/tehNate/npu-king-models/releases/download/models-v1/mmproj-Qwen3.5-0.8B-Q8_0.gguf) |

Upstream Hugging Face copies (primary in the app, with automatic fallback to
this repository's release assets in NPU King **0.7.1+**):

- `https://huggingface.co/ggml-org/Qwen3.5-0.8B-GGUF/resolve/main/Qwen3.5-0.8B-Q4_0.gguf`
- `https://huggingface.co/ggml-org/Qwen3.5-0.8B-GGUF/resolve/main/mmproj-Qwen3.5-0.8B-Q8_0.gguf`

### Manual / adb install (NPU King 0.7.0+)

```bash
curl -L -o Qwen3.5-0.8B-Q4_0.gguf \
  https://github.com/tehNate/npu-king-models/releases/download/models-v1/Qwen3.5-0.8B-Q4_0.gguf
curl -L -o mmproj-Qwen3.5-0.8B-Q8_0.gguf \
  https://github.com/tehNate/npu-king-models/releases/download/models-v1/mmproj-Qwen3.5-0.8B-Q8_0.gguf
sha256sum -c SHA256SUMS
adb push Qwen3.5-0.8B-Q4_0.gguf /sdcard/Android/data/com.batchdaddy/files/models/
adb push mmproj-Qwen3.5-0.8B-Q8_0.gguf /sdcard/Android/data/com.batchdaddy/files/models/
```

Then open NPU King → **OCR + Qwen 3.5-0.8B** → **Verify files**.

## Adding future models

This repository is the distribution home for future NPU King models, including
custom-trained / fine-tuned models (see the training roadmap in
`tehNate/npu-king:docs/TRAINING_TODO.md`).

For each new model:

1. Create a new GitHub Release tag (e.g. `models-v2`) and upload weights as
   release assets — never commit `.gguf` files to Git.
2. Append an entry to `MANIFEST.json` with `id`, base/source, license,
   runtime compatibility, size, SHA-256 and release URL for every file.
3. Add the license text under `licenses/` and attribution to
   `THIRD_PARTY_NOTICES.md`.
4. Update `SHA256SUMS` and document evaluation metrics for custom models.
5. Ship a matching NPU King release that pins the new SHA-256 values and
   verifies them before loading.

Only redistribute weights whose license permits redistribution (Apache-2.0,
MIT, etc.) and keep attribution with the files.
