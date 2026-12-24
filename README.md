# IMDB Sentiment Classifier – Week 1

## Project Overview
A Machine Learning project that classifies IMDB movie reviews as Positive or Negative using Natural Language Processing (NLP).

## Dataset
- IMDB Dataset of 50K Movie Reviews
- Total Reviews: 50,000
- Positive Reviews: 25,000
- Negative Reviews: 25,000

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- CountVectorizer
- Logistic Regression
- Jupyter Notebook

## Methodology
1. Data loading and exploration
2. Class balance analysis
3. Review length analysis and histogram
4. Text cleaning and preprocessing
5. Label encoding
6. Train-test split (80:20)
7. CountVectorizer (10,000 features)
8. Logistic Regression training
9. Model evaluation
10. Custom sentiment predictions

## Model Performance
- Model: Logistic Regression
- Training Reviews: 40,000
- Testing Reviews: 10,000
- Test Accuracy: 87.63%

## Evaluation
- Classification Report
- Confusion Matrix
- Five Custom Review Predictions

## Custom Prediction Analysis
Five custom movie reviews were tested using the trained model.

The model correctly classified several positive and negative reviews.

One interesting observation:
- Review: "The movie was not bad at all."
- Actual sentiment: Positive
- Predicted sentiment: Negative
- Observation: The model struggled to understand the negation in this sentence.

This demonstrates a limitation of the basic Bag-of-Words approach.

## Project Files
- `IMDB_Sentiment_Classifier_Week1.ipynb` – Complete Jupyter Notebook
- `sentiment_classifier.py` – Python implementation
- `sentiment_model.pkl` – Trained Logistic Regression model
- `vectorizer.pkl` – Saved CountVectorizer
- `review_length_histogram.png` – Review length distribution
- `week1_confusion_matrix.png` – Model evaluation chart

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Place `IMDB Dataset.csv` inside the `data` folder.

Run the Python script:

```bash
python sentiment_classifier.py
```

Or open the Jupyter Notebook:

```bash
jupyter notebook
```

## Dataset Source
[Kaggle – IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

## Internship
SkillMe Remote Machine Learning Internship – Week 1

Project: NeuroNLP – Semantic Text Intelligence & Sentiment Studio