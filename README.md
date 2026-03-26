# NLP 2026 Labs Repository (Group 60)

This repository contains the full notebook-based coursework for **NLP 2026**, including four labs, the final report, and the poster submission.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Team](#team)
3. [Repository Structure](#repository-structure)
4. [Lab-by-Lab Guide](#lab-by-lab-guide)
5. [Tech Stack](#tech-stack)
6. [Quick Start](#quick-start)
7. [Running the Notebooks](#running-the-notebooks)
8. [Datasets and Models Used](#datasets-and-models-used)
9. [Reproducibility Notes](#reproducibility-notes)
10. [Troubleshooting](#troubleshooting)
11. [Deliverables](#deliverables)

## Project Overview

The project walks through a practical NLP progression:

- text cleaning and tokenization,
- vocabulary building and n-grams,
- sparse retrieval (Bag-of-Words and TF-IDF),
- sentence/word embedding-based retrieval,
- traditional classifiers for text,
- transformer-based representations with BERT,
- comparison of baseline vs BERT-driven approaches.

All work is implemented in Jupyter notebooks and designed to be run end-to-end.

## Team

- **Yan Radivilov** (`i6314859`)
- **Iva Papukchieva** (`i6398036`)

## Repository Structure

```text
.
├── lab1.ipynb
├── lab2.ipynb
├── lab3.ipynb
├── lab4.ipynb
├── Group 60 Report.pdf
├── Poster_Group60.pdf
└── README.md
```

## Lab-by-Lab Guide

### Lab 1 - From Tokens to Language Models (`lab1.ipynb`)

Focus areas:

- dataset loading and preprocessing,
- regex-based cleaning,
- tokenization and vocabulary construction,
- unigram/n-gram counting,
- simple n-gram language modeling and generation.

Dataset used:

- `tweet_eval` (emoji configuration)

### Lab 2 - Word Vectors and Information Retrieval (`lab2.ipynb`)

Focus areas:

- query-answer retrieval setup,
- answer extraction and indexing,
- Bag-of-Words retrieval,
- TF-IDF retrieval,
- word/sentence embedding approaches,
- retrieval evaluation (including recall-oriented analysis).

Dataset used:

- `sentence-transformers/trivia-qa`

### Lab 3 - Classification and BERT (`lab3.ipynb`)

Focus areas:

- sentiment classification pipeline,
- hand-crafted feature engineering,
- Bag-of-Words features,
- model comparisons (Logistic Regression, SVM, Random Forest),
- BERT tokenizer/model inspection and embedding-based classification.

Dataset and model used:

- `stanfordnlp/imdb`
- `google-bert/bert-base-cased`

### Lab 4 - More BERT (`lab4.ipynb`)

Focus areas:

- analyzing hidden-state behavior across BERT layers,
- sentence representation strategies (`[CLS]` vs token averaging),
- baseline-vs-BERT comparison for NLI-style classification,
- classifier benchmarking and layer-wise experiments.

Dataset and model used:

- `nyu-mll/glue` (`mnli` split configuration)
- `google-bert/bert-base-uncased`

## Tech Stack

Core Python libraries used across notebooks:

- `numpy`, `pandas`, `scipy`
- `matplotlib`, `seaborn`
- `scikit-learn`
- `datasets` (Hugging Face)
- `transformers` (Hugging Face)
- `torch`
- `tqdm`
- Jupyter (`notebook`/`jupyterlab`)

## Quick Start

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install --upgrade pip
pip install jupyterlab numpy pandas scipy scikit-learn matplotlib seaborn tqdm datasets transformers torch
```

### 3. Start Jupyter

```bash
jupyter lab
```

## Running the Notebooks

Recommended order:

1. `lab1.ipynb`
2. `lab2.ipynb`
3. `lab3.ipynb`
4. `lab4.ipynb`

Execution tips:

- Run each notebook from top to bottom on a clean kernel.
- Labs 3 and 4 are heavier; GPU acceleration helps significantly.
- Expect first runs to take longer due to model/dataset downloads.

## Datasets and Models Used

The notebooks download data/models from Hugging Face during execution.

- Datasets:
  - `tweet_eval` (`emoji`)
  - `sentence-transformers/trivia-qa`
  - `stanfordnlp/imdb`
  - `nyu-mll/glue` (`mnli`)
- Models:
  - `google-bert/bert-base-cased`
  - `google-bert/bert-base-uncased`

Internet access is required for these downloads.

## Reproducibility Notes

- The notebooks were authored around Python 3.8 environments; Python 3.8+ is recommended.
- Some outcomes (especially model training/evaluation) can vary slightly by:
  - random initialization,
  - package versions,
  - hardware backend (CPU vs GPU).
- For clean comparisons, rerun notebooks from a fresh kernel and keep dependency versions stable.

## Troubleshooting

### Download/authentication issues (Hugging Face)

- Public datasets/models should usually download without login.
- If access errors appear, retry or authenticate via Hugging Face CLI in your environment.

### Slow execution

- Use GPU when available (especially for Labs 3 and 4).
- Reduce batch sizes if memory becomes constrained.

### Kernel mismatch warning in `lab4.ipynb`

- Notebook metadata may show an older Python tag.
- Use a **Python 3** Jupyter kernel when running the notebook.

## Deliverables

Final deliverables in this repo:

- `Group 60 Report.pdf`
- `Poster_Group60.pdf`

Notebook files contain the full implementation details, intermediate outputs, figures, and analysis.
