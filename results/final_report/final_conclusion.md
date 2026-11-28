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