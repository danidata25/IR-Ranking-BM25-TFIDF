# IR-Ranking-BM25-TFIDF 🔍

Implementation of **TF-IDF** and **BM25** ranking algorithms for an information retrieval system, evaluated on the **Cranfield Corpus**.

---

## Overview

This project builds a complete retrieval pipeline:
- TF-IDF and cosine similarity (sklearn + manual)
- BM25 from scratch (no packages)
- Inverted index-based retrieval for scalability
- Compound ranking using title + body weights
- Evaluated on the Cranfield benchmark corpus

---

## Tasks

| Task | Points | Description |
|------|--------|-------------|
| TF-IDF | 5 pts | TfidfVectorizer (sklearn) |
| Cosine Similarity | 10 pts | Sklearn cosine similarity |
| BM25 | 15 pts | Manual BM25 implementation |
| Top-N | 10 pts | Ranked retrieval |
| TF-IDF on Index | 20 pts | Inverted index-based TF-IDF |
| BM25 on Index | 15 pts | Inverted index-based BM25 |
| Merge Title+Body | 15 pts | Weighted compound ranking |
| Error Analysis | 10 pts | Model mistakes & improvements |

---

## Dataset

**Cranfield Corpus** — a classic IR benchmark:
- 1,400 aerodynamics abstracts
- 225 queries with relevance judgments
- Split: 180 train / 45 test queries

Downloaded automatically from: http://ir.dcs.gla.ac.uk/resources/test_collections/cran/

---

## Key Components

### TF-IDF
- Uses `sklearn.feature_extraction.text.TfidfVectorizer` with English stopword filtering
- Cosine similarity via `sklearn.metrics.pairwise.cosine_similarity`

### BM25
Manual implementation of Best Match 25:
$$\text{score}(D,Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i,D) \cdot (k_1+1)}{f(q_i,D) + k_1 \cdot (1 - b + b \cdot \frac{|D|}{\text{avgdl}})}$$

Parameters: `k1=1.5`, `b=0.75`

### Inverted Index
- Disk-based posting lists (binary format)
- Separate indexes for document **title** and **body**
- Candidate filtering via posting list lookup

### Compound Ranking
Weighted merge of title and body scores:
```python
score = title_weight * title_score + body_weight * body_score
```

---

## Setup

```bash
pip install -r requirements.txt
jupyter notebook ranking_evaluation.ipynb
```

---

## Project Structure

```
IR-Ranking-BM25-TFIDF/
├── ranking_evaluation.ipynb   # Main notebook
├── requirements.txt           # Dependencies
├── .gitignore
└── README.md
```
