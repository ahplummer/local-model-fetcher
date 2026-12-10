# Local models index

Written 2026-12-10. All models are GGUF files, which run in llama.cpp, LM Studio and Ollama.

## Files in this repo

- `models.tsv`: the list of models to keep. Edit this to add or remove a model.
- `fetch-models.sh`: downloads everything in `models.tsv`, records checksums and revisions, and rebuilds `MODELS.md`.
- `MODELS.md`: the generated index of models, sizes, hardware fit and purpose. Do not edit it by hand.
- `gguf/<publisher>/<repo>/NOTES.md`: how to download, verify and run each model.

## Folder rules

- Layout: `~/models/gguf/<publisher>/<repo>/<file>.gguf`
- One `NOTES.md` per model folder.
- `MANIFEST.txt` in each model folder holds SHA-256 checksums; `DOWNLOADS.tsv` records the download date, repo, file and pinned Hugging Face revision.
- Keep one or two quantizations per model (Q4_K_M by default).
- Do not download through Ollama if you want portable files; it stores SHA-named blobs.

## Adding a model

1. Add a line to `models.tsv` (tab-separated: repo, files, fits, use). Separate multiple files with commas, for example a model file plus its `mmproj` file for image input.
2. Run `./fetch-models.sh` from `~/models`. Files already listed in a folder's `MANIFEST.txt` are skipped, so it is safe to re-run.
3. Write a `NOTES.md` in the new model folder.

Run `./fetch-models.sh --index` to rebuild `MODELS.md` without downloading.

Install or update the CLI: `curl -LsSf https://hf.co/cli/install.sh | bash`, or `uv tool install huggingface_hub`; update with `hf update`.

## Models

See [MODELS.md](MODELS.md).

## Git

The repo tracks notes, checksums and the model list only. `.gitignore` excludes `*.gguf` and `.cache/`, because GitHub rejects files over 100 MB. To restore the weights on a new machine, clone the repo and run `./fetch-models.sh`, then check each folder with `sha256sum -c MANIFEST.txt`.

## Sizing

A model fits if its file size plus 1-3 GB for context fits in GPU memory.

- NVIDIA: VRAM decides. 16 GB runs up to 14B models and gpt-oss-20b; 24 GB runs 27-32B at Q4.
- Apple Silicon: by default the GPU can use about two thirds of RAM on machines with 36 GB or less (about 16 GB on a 24 GB Mac), and about three quarters above that. Raise it with `sudo sysctl iogpu.wired_limit_mb=<MB>`.
- CPU only: system RAM decides, and speed drops sharply above about 8B.

## Copy to another machine

```
rsync -avh --progress --exclude '.cache' <user>@<server>:~/models/ ~/models/
```
