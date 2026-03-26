# NLP 2026 Labs - Group 60

Comprehensive repository for the NLP 2026 lab assignments, implemented as Jupyter notebooks.

This project progresses from classical NLP pipelines (cleaning, tokenization, n-grams, sparse vectors) to modern transformer-based workflows (BERT representations and classification).

## Table of Contents

1. [Project Summary](#project-summary)
2. [Team](#team)
3. [Repository Contents](#repository-contents)
4. [Lab Overview](#lab-overview)
5. [Technical Stack](#technical-stack)
6. [Environment Setup](#environment-setup)
7. [How to Run](#how-to-run)
8. [Datasets and Models](#datasets-and-models)
9. [Reproducibility and Performance Notes](#reproducibility-and-performance-notes)
10. [Troubleshooting](#troubleshooting)
11. [Git Workflow (Pull/Rebase/Push)](#git-workflow-pullrebasepush)
12. [Deliverables](#deliverables)

## Project Summary

The notebooks cover an end-to-end NLP learning path:

- text normalization and regex-based preprocessing,
- tokenization and vocabulary building,
- n-gram statistics and language modeling basics,
- retrieval with Bag-of-Words and TF-IDF,
- embedding-based semantic retrieval,
- supervised text classification,
- BERT tokenization, hidden states, and sentence representations,
- baseline vs transformer-based model comparison.

All labs are implemented directly in notebook format for transparency of code, outputs, figures, and written interpretation.

## Team

- Yan Radivilov 
- Iva Papukchieva 

## Repository Contents

| File | Description |
|---|---|
| `lab1.ipynb` | Lab 1: From Tokens to Language Models |
| `lab2.ipynb` | Lab 2: Word Vectors and Information Retrieval |
| `lab3.ipynb` | Lab 3: Classification and BERT |
| `lab4.ipynb` | Lab 4: More BERT |
| `poster_lab2.pdf` | Poster deliverable |
| `report_lab4.pdf` | Report deliverable |
| `README.md` | Project documentation |

## Lab Overview

### Lab 1: From Tokens to Language Models (`lab1.ipynb`)

Main focus:

- preparing and inspecting a real NLP dataset,
- implementing cleaning and tokenization pipelines,
- constructing vocabularies,
- counting unigrams and higher-order n-grams,
- basic language-model style generation and analysis.

Typical outcomes:

- token distributions,
- common vs rare token pairs,
- understanding of how preprocessing impacts downstream modeling.

### Lab 2: Word Vectors and Information Retrieval (`lab2.ipynb`)

Main focus:

- building a retrieval pipeline from query to relevant answer text,
- answer extraction and mapping/indexing,
- sparse retrieval baselines (Bag-of-Words, TF-IDF),
- dense/semantic retrieval using embeddings,
- retrieval evaluation and qualitative error analysis.

Typical outcomes:

- ranked retrieval outputs,
- metric-based comparison across retrieval methods,
- practical understanding of lexical vs semantic matching tradeoffs.

### Lab 3: Classification and BERT (`lab3.ipynb`)

Main focus:

- sentiment classification on movie reviews,
- hand-crafted feature engineering and iterative feature refinement,
- Bag-of-Words feature construction,
- classifier comparison (Logistic Regression, Linear SVM, Random Forest),
- transition to BERT-based text representations for classification.

Typical outcomes:

- baseline and improved classification metrics,
- clear comparison of feature families and model classes,
- practical experience integrating transformer embeddings into classical ML.

### Lab 4: More BERT (`lab4.ipynb`)

Main focus:

- deeper investigation of BERT internals and hidden states,
- sentence representation strategies (`[CLS]` vs token averaging),
- layer-wise representation experiments,
- baseline vs BERT evaluation for NLI-style classification.

Typical outcomes:

- interpretation of representation quality across layers,
- benchmark comparisons between sparse and transformer-based methods,
- stronger intuition for where BERT gains come from in practice.

## Technical Stack

Core libraries used in the notebooks:

- Python, Jupyter
- `numpy`, `pandas`, `scipy`
- `matplotlib`, `seaborn`
- `scikit-learn`
- `datasets` (Hugging Face)
- `transformers` (Hugging Face)
- `torch`
- `tqdm`

## Environment Setup

Recommended: Python `3.8+` in a dedicated virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyterlab numpy pandas scipy scikit-learn matplotlib seaborn tqdm datasets transformers torch
```

If you prefer classic Notebook instead of JupyterLab:

```bash
python -m pip install notebook
```

## How to Run

Start Jupyter:

```bash
jupyter lab
```

Recommended execution order:

1. `lab1.ipynb`
2. `lab2.ipynb`
3. `lab3.ipynb`
4. `lab4.ipynb`

Execution guidance:

- run each notebook from top to bottom on a fresh kernel,
- avoid skipping setup/import cells,
- for fair metric comparison, keep preprocessing and split logic unchanged,
- re-run full notebooks after major edits to ensure outputs are consistent.

## Datasets and Models

Referenced directly in the notebooks:

- Datasets:
  - `tweet_eval` (Lab 1)
  - `sentence-transformers/trivia-qa` (Lab 2)
  - `stanfordnlp/imdb` (Lab 3)
  - `nyu-mll/glue` with `mnli` configuration (Lab 4)
- Transformer model checkpoints:
  - `google-bert/bert-base-cased` (Lab 3)
  - `google-bert/bert-base-uncased` (Lab 4)

Notes:

- internet access is required for first-time dataset/model downloads,
- cached downloads make subsequent runs much faster.

## Reproducibility and Performance Notes

- Notebooks were authored around Python 3.8 kernels.
- Small metric differences may appear due to:
  - randomization in data splitting/training,
  - package version differences,
  - hardware backend (CPU vs GPU).
- Labs 3 and 4 are heavier; GPU is strongly recommended for faster turnaround.
- For best reproducibility:
  - use a clean environment,
  - pin package versions if preparing final reports,
  - rerun full notebooks before submission/export.

## Troubleshooting

### 1. Push rejected (`non-fast-forward`)

Your local branch is behind remote. Use:

```bash
git pull --rebase origin main
git push origin main
```

If conflicts appear:

```bash
git status
# resolve files
git add <resolved-files>
git rebase --continue
git push origin main
```

### 2. Hugging Face download/auth issues

- retry with stable internet,
- ensure no local firewall/proxy blocks,
- authenticate with Hugging Face CLI if needed for specific assets.

### 3. Notebook kernel warnings

- choose a Python 3 kernel in Jupyter,
- verify the selected kernel matches your virtual environment.

### 4. Slow notebook execution

- use GPU for transformer-heavy sections,
- reduce batch size if memory is constrained,
- avoid re-running expensive cells unless inputs changed.

## Git Workflow (Pull/Rebase/Push)

Suggested daily workflow to avoid push errors:

```bash
git add .
git commit -m "Describe your change"
git pull --rebase origin main
git push origin main
```

This keeps your branch linear and minimizes merge commits in collaborative work.

## Deliverables

Current submission artifacts in this repository:

- `poster_lab2.pdf`
- `report_lab4.pdf`

The notebooks (`lab1.ipynb` to `lab4.ipynb`) contain the full code, intermediate outputs, and analysis narrative for the labs.
