# IMDB Sentiment Analysis — Final Report

Generated: 2026-11-28 10:55:14

## 1. Model Performance Comparison

| Model    |   Accuracy |   Precision |   Recall |   F1_Score |   ROC_AUC |
|:---------|-----------:|------------:|---------:|-----------:|----------:|
| TF-IDF   |     0.9033 |      0.9033 |   0.9032 |     0.9033 |    0.9660 |
| Word2Vec |     0.8448 |      0.8495 |   0.8380 |     0.8437 |    0.9223 |
| BERT     |     0.8726 |      0.8748 |   0.8698 |     0.8723 |    0.9462 |

## 2. Key Research Findings

1. The highest F1-score was achieved by TF-IDF (0.9033), indicating the strongest balance between precision and recall among the evaluated models.
2. The highest accuracy was achieved by TF-IDF (0.9033).
3. The highest precision was achieved by TF-IDF (0.9033).
4. The highest recall was achieved by TF-IDF (0.9032).
5. The highest ROC-AUC was achieved by TF-IDF (0.9660), representing the strongest ranking performance across the evaluated models.
6. The difference between the highest and lowest F1-scores was 0.0596 (5.96 percentage points).
7. Pairwise McNemar test results are available. Statistical significance should be interpreted using adjusted p-values where provided, rather than performance differences alone.
8. The dataset exploration identified 123 exact duplicate reviews across the official training and testing partitions, with zero conflicting labels among those duplicates. This overlap may make test performance optimistic and limits the independence of the final evaluation.

## 3. Statistical Comparison

| Model_A   | Model_B   |   Both_Correct |   A_Only_Correct |   B_Only_Correct |   Both_Wrong |   Statistic |      P_Value |   Bonferroni_Adjusted_P | Significant_at_0.05   |
|:----------|:----------|---------------:|-----------------:|-----------------:|-------------:|------------:|-------------:|------------------------:|:----------------------|
| TF-IDF    | Word2Vec  |          20328 |             2254 |              791 |         1627 |     701.952 | 1.12517e-154 |            3.37551e-154 | True                  |
| TF-IDF    | BERT      |          20669 |             1913 |             1147 |         1271 |     191.25  | 1.69624e-43  |            5.08872e-43  | True                  |
| Word2Vec  | BERT      |          19596 |             1523 |             2220 |         1661 |     129.419 | 5.49072e-30  |            1.64722e-29  | True                  |

## 4. Conclusion

## Conclusion

This project investigated the effectiveness of three text representation
approaches—TF-IDF, Word2Vec, and BERT embeddings—for IMDB movie review
sentiment classification. The primary objective was to evaluate how
different approaches to representing textual information influence
classification performance and to identify the trade-offs between
traditional feature extraction and contextual language representations.

The experimental comparison considered accuracy, precision, recall,
F1-score, and ROC-AUC. Among the evaluated models, TF-IDF achieved
the highest F1-score of 0.9033. Its accuracy, precision, recall, and
ROC-AUC were 0.9033, 0.9033, 0.9032, and
0.9660, respectively. The highest accuracy across all evaluated
models was achieved by TF-IDF. These results demonstrate
that the best-performing approach should be assessed using multiple
evaluation metrics rather than accuracy alone. In particular, F1-score
provides a useful balance between precision and recall when comparing
sentiment classification systems.

The results also demonstrate the value of comparing different text
representation strategies under a common evaluation framework. TF-IDF
provides a sparse representation based on word importance, Word2Vec
represents words through learned dense vectors, and BERT generates
contextual representations that account for surrounding text. Their
relative performance and computational requirements should be considered
together when selecting an approach for a practical application. The
observed results describe the specific configurations tested in this
project; they should not be interpreted as proof that one representation
method will always outperform the others.

Several limitations should be acknowledged. Dataset exploration
identified 123 exact duplicate reviews across the official training and
testing partitions, although no conflicting labels were identified among
those duplicates. This overlap may inflate evaluation scores because
some identical reviews can appear in both partitions. Consequently,
the reported test performance should be interpreted with caution.
Furthermore, the BERT experiment used frozen pretrained embeddings
with a separate classifier, rather than end-to-end fine-tuning of BERT.
Its results therefore represent that particular experimental design,
not every possible BERT configuration.

Future work should evaluate the models on a deduplicated, independently
held-out test set, investigate more extensive hyperparameter optimization,
and compare frozen BERT embeddings with fine-tuned transformer models.
Additional experiments could examine errors involving sarcasm, negation,
long reviews, and mixed sentiment. Overall, this project provides a
structured comparison of three widely used text representation
approaches and highlights the importance of evaluation quality,
reproducibility, and computational considerations in sentiment analysis.
