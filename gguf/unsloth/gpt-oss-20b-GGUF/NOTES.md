# gpt-oss-20b (Q4_K_M)

- Source: unsloth/gpt-oss-20b-GGUF
- File: gpt-oss-20b-Q4_K_M.gguf
- Size on disk: about 11.6 GB
- Hardware fit: fits a 16 GB GPU; workable on the 24 GB Mac mini
- Licence: Apache 2.0 (as listed on the repo page)
- Best for: reasoning-heavy tasks
- Other quants in the repo: UD-Q4_K_XL (11.9 GB), Q8_0 (12.1 GB), F16 (13.8 GB)
- Alternative source: ggml-org/gpt-oss-20b-GGUF has `gpt-oss-20b-MXFP4.gguf` (12.1 GB), the model's native format. That repo also holds EAGLE3 draft models for speculative decoding, so always name the file when downloading from it.
- Download date, SHA-256 and pinned revision: see `MANIFEST.txt` and `DOWNLOADS.tsv` in this folder. The SHA-256 matches the hash Hugging Face publishes for this file.

## Download

From `~/models`, with this model listed in `models.tsv`:

```
./fetch-models.sh
```

Manual fallback:

```
hf download unsloth/gpt-oss-20b-GGUF gpt-oss-20b-Q4_K_M.gguf \
  --local-dir ~/models/gguf/unsloth/gpt-oss-20b-GGUF
```

## Verify

```
cd ~/models/gguf/unsloth/gpt-oss-20b-GGUF
sha256sum -c MANIFEST.txt
```

## Run

llama.cpp:

```
llama-server -m ~/models/gguf/unsloth/gpt-oss-20b-GGUF/gpt-oss-20b-Q4_K_M.gguf -c 8192
```

Add `--n-gpu-layers 999` to offload all layers to a GPU (NVIDIA build or Apple Silicon).

LM Studio: set the models folder to `~/models/gguf`. The file must sit exactly two folders below it (`publisher/model/file.gguf`), which this layout already does.

Ollama: create a `Modelfile` containing `FROM ~/models/gguf/unsloth/gpt-oss-20b-GGUF/gpt-oss-20b-Q4_K_M.gguf` (use the full absolute path), then run `ollama create gpt-oss-20b -f Modelfile` and `ollama run gpt-oss-20b`.
