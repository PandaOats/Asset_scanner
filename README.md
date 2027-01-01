# Asset Scanner

Screens a folder of game art for unsafe content before it ships. Each image is classified with Google's [ShieldGemma 2](https://huggingface.co/google/shieldgemma-2-4b-it) vision model against three policies, and the results are written to a plain-text report.

## How it works

1. Load ShieldGemma 2 once and run it on CUDA if a GPU is available, otherwise CPU.
2. Walk the target folder, skipping files that aren't valid images, up to a configurable limit (`MAX_IMAGES`).
3. For each image, get a probability for each policy: **sexually explicit**, **dangerous content** and **violence/gore**.
4. Flag any policy above a 0.5 threshold and write the file name, verdict and raw probabilities to `<folder>_result.txt`.

Example reports from two sample asset folders are in `Game1_result.txt` and `Gladihoppers_result.txt`.

## Run

```sh
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install torch transformers pillow requests
hf auth login                    # ShieldGemma 2 is a gated model
python image_process.py path/to/asset_folder
```

## Model attribution

This project uses [ShieldGemma 2-4B-IT](https://huggingface.co/google/shieldgemma-2-4b-it) by Google, released under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms). Model weights are not redistributed; you need to accept the Gemma Terms of Use on Hugging Face to download and run the model.

Zeng et al., *ShieldGemma 2: Robust and Tractable Image Content Moderation*, 2025. [arXiv:2504.01081](https://arxiv.org/abs/2504.01081)
