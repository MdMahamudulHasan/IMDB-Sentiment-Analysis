# IMDB Sentiment Analysis: TF-IDF vs Word2Vec vs BERT

A comparative Natural Language Processing (NLP) project that evaluates three text representation approaches for binary sentiment classification using the IMDB movie review dataset.

## Project Overview

This project investigates how different text representation techniques influence sentiment classification performance. Three approaches are implemented and evaluated:

- **TF-IDF:** Traditional sparse text representation based on term frequency and inverse document frequency.
- **Word2Vec:** Dense word-vector representations that capture semantic relationships between words.
- **BERT:** Contextual text embeddings generated using a pretrained BERT encoder.

The models are compared using accuracy, precision, recall, F1-score, ROC-AUC, and pairwise statistical significance testing.

## Objectives

1. Explore and preprocess the IMDB movie review dataset.
2. Develop sentiment classification pipelines using TF-IDF, Word2Vec, and BERT embeddings.
3. Evaluate model performance using standard classification metrics.
4. Compare the strengths and weaknesses of the three representation approaches.
5. Conduct pairwise McNemar tests with Bonferroni correction.
6. Present evidence-based findings and identify limitations for future research.

## Dataset

The project uses the IMDB movie review dataset containing 50,000 labeled reviews.

| Dataset characteristic | Value |
|---|---:|
| Total reviews | 50,000 |
| Training partition | 25,000 |
| Testing partition | 25,000 |
| Positive training reviews | 12,500 |
| Negative training reviews | 12,500 |
| Positive testing reviews | 12,500 |
| Negative testing reviews | 12,500 |

The dataset contains balanced positive and negative sentiment classes.

**Dataset source:** [IMDB Large Movie Review Dataset — Stanford AI Lab](https://ai.stanford.edu/~amaas/data/sentiment/)

## Methodology

The project follows these main stages:

1. **Dataset Exploration:** Review distribution, review length, duplicate analysis, and dataset statistics.
2. **Text Preprocessing:** HTML cleanup, normalization, tokenization, and text preparation.
3. **TF-IDF:** Transform reviews into sparse numerical feature vectors.
4. **Word2Vec:** Generate dense word representations and document-level features.
5. **BERT Embeddings:** Extract contextual embeddings using a pretrained BERT encoder. The encoder is frozen, and a separate Logistic Regression classifier is used.
6. **Model Evaluation:** Evaluate all approaches on the same official testing partition.
7. **Comparative Analysis:** Compare performance metrics, error patterns, and computational considerations.
8. **Statistical Testing:** Apply pairwise McNemar tests with Bonferroni correction.

## Experimental Results

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| **TF-IDF** | **90.33%** | **90.33%** | **90.32%** | **90.33%** | **96.60%** |
| BERT | 87.26% | 87.48% | 86.98% | 87.23% | 94.62% |
| Word2Vec | 84.48% | 84.95% | 83.80% | 84.37% | 92.23% |

### Overall Ranking

| Rank | Model | Composite Score |
|---:|---|---:|
| 1 | TF-IDF | 0.915813 |
| 2 | BERT | 0.887126 |
| 3 | Word2Vec | 0.859648 |

The composite score is an exploratory equal-weight average of the five evaluation metrics, not an independently validated performance measure.

### Statistical Significance

Pairwise McNemar tests were conducted with Bonferroni correction.

| Model Comparison | Adjusted p-value | Significant at 0.05 |
|---|---:|---|
| TF-IDF vs Word2Vec | 3.38 × 10⁻¹⁵⁴ | Yes |
| TF-IDF vs BERT | 5.09 × 10⁻⁴³ | Yes |
| Word2Vec vs BERT | 1.65 × 10⁻²⁹ | Yes |

All three pairwise comparisons showed statistically significant differences in prediction outcomes.

## Key Findings

1. TF-IDF achieved the highest accuracy, precision, recall, F1-score, and ROC-AUC.
2. BERT embeddings outperformed Word2Vec across all five evaluation metrics in these experiments.
3. TF-IDF achieved an F1-score of 90.33%, compared with 87.23% for BERT and 84.37% for Word2Vec.
4. All three pairwise model comparisons were statistically significant after Bonferroni correction.
5. More complex contextual representations did not automatically produce better results in this particular experimental setup.
6. Model selection should consider computational cost and evaluation quality in addition to predictive performance.

## Limitations

Dataset exploration identified 123 exact duplicate reviews across the official training and testing partitions, with no conflicting labels among those duplicates. This overlap may make the reported test results optimistic and limits the independence of the evaluation.

The BERT experiment used frozen pretrained embeddings with a separate Logistic Regression classifier, rather than end-to-end BERT fine-tuning. Therefore, the results represent the specific configurations evaluated in this project.

## Future Work

- Evaluate all approaches on a deduplicated, independently held-out test set.
- Compare frozen BERT embeddings with end-to-end fine-tuned transformer models.
- Explore alternative classifiers and hyperparameter configurations.
- Investigate sarcasm, negation, and mixed-sentiment reviews.
- Conduct a more standardized end-to-end computational efficiency comparison.

## Project Structure

```text
IMDB-Sentiment-Analysis/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── notebooks/
│   └── IMDB_Sentiment_Analysis.ipynb
│
├── results/
│   ├── metrics/
│   ├── visualizations/
│   └── final_report/
│
└── src/
```

The exact directory contents may vary depending on which project artifacts are included in the repository. Large datasets, embeddings, and model checkpoints are excluded from Git.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/IMDB-Sentiment-Analysis.git
cd IMDB-Sentiment-Analysis
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

The primary experiments are organized in the Jupyter Notebook.

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Configure the dataset and project directory paths.
3. Run the cells in sequence.
4. Review the model performance comparison and final report.

Large datasets and pretrained model artifacts must be obtained or generated separately; they are not included in this Git repository.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- NLTK
- Gensim
- Hugging Face Transformers
- PyTorch
- Matplotlib and Seaborn
- Statsmodels
- Git and GitHub

## Author

**Md Mahamudul Hasan**

GitHub: [MdMahamudulHasan](https://github.com/MdMahamudulHasan)

---

**Project:** IMDB Movie Review Sentiment Analysis  
**Domain:** Natural Language Processing (NLP)  
**Task:** Binary Sentiment Classification  
**Approaches:** TF-IDF, Word2Vec, BERT Embeddings
