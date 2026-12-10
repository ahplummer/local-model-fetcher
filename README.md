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

## Machines

- Home server: about 863 GB free on the data volume (2 TB); about 16 GB RAM; no working NVIDIA driver, so storage and CPU only. Keep models in the home directory, not the small system partition.
- Mac mini 24 GB: Qwen3.8 27B (~17.6 GB at Q4) is tight; prefer 14B-20B models.
- Future NVIDIA build: VRAM decides. 16 GB runs up to 14B and gpt-oss-20b; 24 GB runs 27-32B.

## Copy to another machine

```
rsync -avh --progress --exclude '.cache' <user>@<server>:~/models/ ~/models/
```
