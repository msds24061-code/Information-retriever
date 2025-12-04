# Article Retrieval System

This project implements an **Information Retrieval (IR) system** for searching through a dataset of articles using **BM25**, **TF-IDF**, and a **hybrid approach**. It also generates a **ground truth dataset** and provides an **automatic evaluation framework**.

---

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Dataset](#dataset)
* [Installation](#installation)
* [Usage](#usage)

  * [Preprocessing](#preprocessing)
  * [Search Functions](#search-functions)
  * [Ground Truth Generation](#ground-truth-generation)
  * [Evaluation](#evaluation)
* [Dependencies](#dependencies)
* [Files](#files)
* [License](#license)
* [Author](#author)

---

## Overview

This project allows users to search for relevant articles based on queries generated from **headings** or **key phrases**. The system supports:

1. **BM25 ranking**
2. **TF-IDF cosine similarity ranking**
3. **Hybrid ranking** combining BM25 and TF-IDF scores

The system also evaluates retrieval performance automatically using **precision, recall, F1-score, and average precision**.

---

## Features

* Tokenizes articles and headings while removing stopwords.
* Generates ground truth queries from headings and frequent phrases.
* Implements **BM25**, **TF-IDF**, and **hybrid search** functions.
* Provides **automatic evaluation** of search results against ground truth.
* Supports **fuzzy matching** of queries to handle minor differences.

---

## Dataset

* Input dataset: `Articles.csv`
* CSV must contain at least the following columns:

  * `Heading` — the title of the article
  * `Article` — the main content
* Missing values are automatically filled with empty strings.
* Each article is assigned a unique `doc_id`.

---

## Installation

Clone the repository and install dependencies:

```bash
pip install -q pandas numpy nltk scikit-learn rank-bm25 matplotlib seaborn thefuzz[speedup]
```

Download NLTK stopwords:

```python
import nltk
nltk.download('stopwords')
```

---

## Usage

### Preprocessing

* Articles and headings are tokenized, converted to lowercase, and stripped of punctuation and stopwords.
* Preprocessed tokens are stored in `df['tokens']` and `df['heading_tokens']`.

```python
tokens = preprocess("Sample heading text")
```

### Search Functions

* **BM25 search**

```python
results = search_bm25("query text", k=5)
```

* **TF-IDF search**

```python
results = search_tfidf("query text", k=5)
```

* **Hybrid search**

```python
results = hybrid_search("query text", k=5, bm25_weight=0.6, tfidf_weight=0.4)
```

### Ground Truth Generation

* Queries are generated from headings and frequent key phrases.
* Relevant documents are found based on token overlap.
* Ground truth is saved as:

```text
ground_truth_from_articles.csv
ground_truth.json
```

### Evaluation

* The `AutomaticEvaluator` class evaluates queries against the ground truth.
* Metrics include: **precision, recall, F1-score, average precision**.

```python
evaluator = AutomaticEvaluator(df, ground_truth)
results = search_bm25("query text")
metrics = evaluator.evaluate_query("query text", results, k=5)
```

---

## Dependencies

* Python 3.8+
* `pandas`, `numpy`, `nltk`, `scikit-learn`, `rank-bm25`, `matplotlib`, `seaborn`, `thefuzz`

---

## Files

* `Articles.csv` — input dataset
* `ground_truth.json` — generated ground truth
* `ground_truth_from_articles.csv` — ground truth in CSV format
* `ir_system.py` — main code (if separated)
* `README.md` — project documentation

---

## License

This project is open source and free to use for academic and research purposes.

---

## Author
Summyya Waheed