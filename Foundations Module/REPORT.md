# SMS Spam Detection — Foundations Module

## Project report

### Research question

How well can a simple machine-learning classifier distinguish spam from legitimate SMS messages?

### Dataset

The project uses the [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection). Messages are labeled as `spam` or `ham` (legitimate). The notebook removes missing and duplicate messages and cleans the labels and text before training.

### Approach

- Split the data into 80% training and 20% test sets using random seed 42.
- Use a most-frequent DummyClassifier as a baseline to establish how well a model performs when it always predicts the majority class without learning patterns from the message content.
- Convert text to TF-IDF features using word unigrams and bigrams.
- Train a logistic regression classifier.
- Compare accuracy, precision, recall, F1, and ROC-AUC;
### Results

The Logistic Regression model achieved 97.48% accuracy, 100% precision and 78.69% recall on the test dataset.

Although these results are encouraging, the model did not identify every spam message. It missed 26 actual spam messages. This is an important limitation because high accuracy does not necessarily mean that a spam detection model catches most unwanted messages.

Accuracy alone does not provide a complete picture of model performance. I therefore evaluated precision, recall, F1-score, and ROC-AUC to understand how well the model identifies spam and distinguishes it from legitimate messages.


Precision (100%): Every message predicted as spam was genuinely spam. In this particular test set, no legitimate messages were incorrectly classified as spam.



Recall (78.69%): The model detected about 79% of spam messages but missed 21%.



F1-score (88.07%): The F1-score of 88.07% combines precision and recall. It indicates strong performance overall, but the lower recall shows that the model still misses some spam messages.



ROC-AUC (0.9881): Indicates excellent ability to distinguish spam from legitimate messages across different thresholds. It does not mean 98.81% accuracy.

### Limitation 
The results do not guarantee similar performance in a real-world deployment.

### Run the notebook

Install the required packages:


Open [Notebook.ipynb](Notebook.ipynb) and run its cells from top to bottom. It downloads the dataset when needed and creates `metrics.csv`, `confusion_matrix.png`, and `spam_pipeline.joblib` in the working directory.
