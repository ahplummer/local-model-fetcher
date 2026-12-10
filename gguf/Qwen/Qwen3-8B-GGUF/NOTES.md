# Qwen3 8B (Q4_K_M)

- Source: Qwen/Qwen3-8B-GGUF
- File: Qwen3-8B-Q4_K_M.gguf
- Size on disk: about 5.0 GB
- Hardware fit: runs on CPU with 8-16 GB RAM (about 8-15 tok/s on 16 GB CPU-only is an estimate); fits easily on a 16 GB GPU
- Licence: Apache 2.0 (confirm on the model card)
- Best for: fast everyday chat; the default light model
- Download date, SHA-256 and pinned revision: see `MANIFEST.txt` and `DOWNLOADS.tsv` in this folder. The SHA-256 matches the hash Hugging Face publishes for this file.

## Download

From `~/models`, with this model listed in `models.tsv`:

```
./fetch-models.sh
```

Manual fallback:

```
hf download Qwen/Qwen3-8B-GGUF Qwen3-8B-Q4_K_M.gguf \
  --local-dir ~/models/gguf/Qwen/Qwen3-8B-GGUF
```

## Verify

```
cd ~/models/gguf/Qwen/Qwen3-8B-GGUF
sha256sum -c MANIFEST.txt
```

## Run

llama.cpp:

```
llama-server -m ~/models/gguf/Qwen/Qwen3-8B-GGUF/Qwen3-8B-Q4_K_M.gguf -c 8192
```

Add `--n-gpu-layers 999` to offload all layers to a GPU (NVIDIA build or Apple Silicon).

LM Studio: set the models folder to `~/models/gguf`. The file must sit exactly two folders below it (`publisher/model/file.gguf`), which this layout already does.

Ollama: create a `Modelfile` containing `FROM ~/models/gguf/Qwen/Qwen3-8B-GGUF/Qwen3-8B-Q4_K_M.gguf` (use the full absolute path), then run `ollama create qwen3-8b -f Modelfile` and `ollama run qwen3-8b`.
