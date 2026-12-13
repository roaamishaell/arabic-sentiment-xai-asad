# arabic-sentiment-xai-asad

Code and results for the article **"Evaluating LIME, SHAP and Integrated Gradients for Arabic Sentiment Analysis on ASAD"** by Roaa Mishael and Manar Alkhatib (Faculty of Engineering and Computer Science, The British University in Dubai). The article is under review.

The study compares four sentiment classifiers (TF-IDF logistic regression, TF-IDF linear SVM, MARBERT and ARBERT) on a leakage-checked split of the ASAD Twitter dataset. It then evaluates LIME, permutation SHAP and Layer Integrated Gradients explanations of MARBERT's predictions for faithfulness, stability, ratings by Arabic-fluent evaluators and computational cost.

## Contents

Download and unzip `github_upload.zip`. It contains:

- `notebook/` – the complete notebook that produced every result (run `full_20261102T121322Z_9b2080`)
- `results/` – all result files, organised by analysis (data audit, the four models, explanations, faithfulness, stability, human evaluation, runtime, statistical tests, follow-up analyses and reproducibility records)
- `requirements.txt` – package versions used (Python 3.13, CPU only)

## Data

The tweets come from ASAD (Alharbi et al., 2021), through the labelled file of the public KAUST Arabic Sentiment Analysis 2021 competition. This repository does not contain tweet texts: tweets are identified by `Tweet_id`. The split IDs in `results/15_Reproducibility` recreate the exact training, validation and test partitions. Files that could identify the human evaluators are not included.

## Licence

Code: MIT licence. The ASAD data remain under the terms set by their authors.
