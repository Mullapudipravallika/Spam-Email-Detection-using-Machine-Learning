# Spam Email Detection using Machine Learning

## Overview

A machine learning-based text classification system designed to
identify spam messages using Natural Language Processing (NLP)
and supervised learning techniques. The project demonstrates text
preprocessing, feature extraction, model training and evaluation.

## Features

- Binary classification of spam and non-spam messages
- Text preprocessing and label encoding
- TF-IDF feature extraction
- Multinomial Naive Bayes classification
- Model accuracy evaluation
- Sample message prediction

## Technology Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization

## Dataset

SMS Spam Collection Dataset obtained from Kaggle.

The dataset contains labelled spam and legitimate messages
used for supervised model training and testing.

## Machine Learning Workflow

1. Load and preprocess the dataset.
2. Convert text labels into numerical values.
3. Split the dataset into training and testing sets (80:20).
4. Transform text into numerical features using TF-IDF.
5. Train the Multinomial Naive Bayes classifier.
6. Evaluate model performance on unseen test data.
7. Predict whether a sample message is spam or not spam.

## Model Performance

| Metric | Result |
|---|---|
| Algorithm | Multinomial Naive Bayes |
| Feature Extraction | TF-IDF |
| Reported Test Accuracy | Approximately 97% |
| Classification Type | Binary Classification |

## Installation and Execution

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Ensure that the dataset file `spam.csv` is available in
the project directory.

Run the classifier:

```bash
python spam_classifer.py
```

## Project Status

The machine learning classification pipeline has been implemented
and evaluated on the SMS Spam Collection dataset, demonstrating
practical knowledge of NLP, supervised learning, text classification
and model evaluation.

## Future Enhancements

- Precision, recall and F1-score evaluation
- Validation on email-specific datasets
- Comparison with additional classification algorithms
- Web application integration
- Cloud deployment 

## Project Type

AI/ML Internship Portfolio Project 
