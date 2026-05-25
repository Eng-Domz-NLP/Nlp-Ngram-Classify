N-gram Language Models & News Classification

Educational NLP toolkit: improved N-gram language modeling on WikiText-2 and news-topic classification on AG News, with from‑scratch NumPy implementations and scikit-learn baselines.

## Project Overview

- Implements an end-to-end N-gram language modeling pipeline (unigram → 5-gram) with preprocessing, Laplace smoothing, interpolation, perplexity evaluation, and safe inference. See `notebooks/Part_1.ipynb`.
- Implements news-topic classification on AG News with: a from-scratch Multinomial Naive Bayes, a from-scratch Multinomial Logistic Regression (SGD), binary bigram features, and scikit-learn comparisons. See `notebooks/Part_2.ipynb`.

## Structure

- `notebooks/Part_1.ipynb` — N-gram modeling experiments and analysis.
- `notebooks/Part_2.ipynb` — AG News preprocessing, from-scratch classifiers, and scikit-learn baselines.
- `notebooks/test_ngc.py` — optional NGC SDK sample (not required for core experiments).

## Quickstart

1. Clone the repository:

```
git clone https://github.com/Eng-Domz-NLP/Nlp-Ngram-Classify.git
cd Nlp-Ngram-Classify
```

2. Create and activate a Python environment, then install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python -c "import nltk; nltk.download('punkt')"
```

3. Open the notebooks in Jupyter / JupyterLab and run cells interactively:

- `notebooks/Part_1.ipynb` — reproduce n-gram experiments and perplexity tables.
- `notebooks/Part_2.ipynb` — run preprocessing, train from-scratch models, and compare to scikit-learn.

## Requirements

This project was developed with Python 3.8+. Minimal dependencies are listed in `requirements.txt`.

## Notes on Reproducibility

- Datasets are loaded via Hugging Face `datasets` (WikiText-2 and AG News) and downloaded at runtime. No dataset files are stored in the repository.
- Notebooks include fixed seeds and notes on memory usage and numeric stability.

## Results

Each notebook prints evaluation metrics (perplexity, accuracy, classification reports). See the top cells of each notebook for analysis and commentary.

## License

This repository is released under the MIT License. See `LICENSE`.

## Contact

Project author: Eng-Domz (replace with your name). Issues and contributions are welcome.
