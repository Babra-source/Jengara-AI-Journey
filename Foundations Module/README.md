# SMS Spam Detection — Foundations Module

## Project report

### Research question

How well can a simple machine-learning classifier distinguish spam from legitimate SMS messages?

### Dataset

The project uses the [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection). Messages are labeled as `spam` or `ham` (legitimate). The notebook removes missing and duplicate messages and cleans the labels and text before training.

### Approach

- Split the data into 80% training and 20% test sets using random seed 42.
- Use a most-frequent `DummyClassifier` as a baseline.
- Convert text to TF-IDF features using word unigrams and bigrams.
- Train a logistic regression classifier.
- Compare accuracy, precision, recall, F1, and ROC-AUC; also generate a classification report and confusion matrix.

### Results

The published notebook has its saved cell outputs cleared. Run the notebook to generate the metric values and plots, then record the measured results and your interpretation here. Avoid drawing conclusions until you have reviewed the test-set results, especially false positives and false negatives.

### Run the notebook

Install the required packages:

```bash
pip install pandas numpy scikit-learn matplotlib joblib
```

Open [Notebook.ipynb](Notebook.ipynb) and run its cells from top to bottom. It downloads the dataset when needed and creates `metrics.csv`, `confusion_matrix.png`, and `spam_pipeline.joblib` in the working directory.
