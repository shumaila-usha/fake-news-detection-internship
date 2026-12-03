# Fake News Detection — Internship Project

A text classification project completed during my AI/ML internship at Solutionave.

The project compares machine learning models that classify news articles using the dataset labels: Real (0) and Fake (1).

## Tools
- Python
- pandas
- scikit-learn
- Matplotlib
- Jupyter Notebook

## Dataset and Preparation
- Input files: Fake.csv and True.csv
- Used article text as the input feature.
- Normalised text and removed exact repeated texts.
- Checked for text overlap between splits.
- Retained 38,638 articles.
- Used a stratified split: 60% training, 20% validation and 20% testing.
- Learned the TF-IDF vocabulary from training data only, with up to 20,000 features.

## Models Compared
- Majority baseline
- Logistic Regression
- Multinomial Naive Bayes
- Linear SVM

## Validation Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Majority baseline | 54.84% | 35.42% |
| Logistic Regression | 98.77% | 98.76% |
| Naive Bayes | 95.43% | 95.38% |
| Linear SVM | 99.53% | 99.53% |

Linear SVM was selected using the highest validation Macro F1.

## Final Test Results
- Test articles: 7,728
- Accuracy: 99.51%
- Macro F1: 99.50%
- Incorrect predictions: 38

## How to Run
1. Install the required packages:
   `pip install pandas scikit-learn matplotlib notebook`
2. Place Fake.csv and True.csv directly in your Downloads folder, as expected by the notebook.
3. Open Fake_News_Detection.ipynb in Jupyter.
4. Run the cells from top to bottom.

The dataset files are not included in this repository.

## Limitations
- This model predicts dataset categories; it does not verify facts.
- Source and writing-style clues may influence predictions.
- Near-duplicate articles may remain.
- Performance on new sources, topics and dates has not been established.

## Author
Shumaila Anwaar
