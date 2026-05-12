# Crop Disease Detection System

A text-based crop disease detection system using Sentence Transformers + FAISS similarity search, with optional pesticide recommendations and LIME-based keyword explanations.

## Project Structure

- `modified_final.py` — main script
- `requirements.txt` — Python dependencies
- `dataset/` — place datasets here (not committed by default)
- `screenshots/` — optional images
- `results/` — optional outputs (plots, tables)

## Setup

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Dataset

Put these files in `dataset/`:
- `PlantVillage_train_prompts.json`
- `pesticide dataset (2).xlsx` (optional)

## Run

```bash
python modified_final.py
```

Type `exit` to quit.

## Notes

- The script trains a model, builds a FAISS index, evaluates multiple models, and then starts an interactive loop.
- If you want to upload the dataset to GitHub, tell me the file size and I can set up **Git LFS** if necessary.
