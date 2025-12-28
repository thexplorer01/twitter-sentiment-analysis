# Twitter Sentiment Analysis & Classification 🐦

## Overview
This project analyzes public sentiment from tweets using Natural Language Processing (NLP). It cleans raw text data, visualizes sentiment trends (Positive/Negative/Neutral), and builds a Machine Learning model to classify new tweets automatically.

## Features
* **Data Cleaning:** Regex-based pipeline to remove hashtags, links, and emojis.
* **Sentiment Scoring:** Uses `TextBlob` to assign polarity scores.
* **Visualization:** Generates WordClouds and frequency distributions.
* **Predictive Modeling:** Implements a Naive Bayes Classifier (`MultinomialNB`) to predict sentiment.

## Tech Stack
* **Python**
* **NLTK / TextBlob** (NLP)
* **Scikit-Learn** (Machine Learning)
* **Matplotlib / Seaborn** (Visualization)

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt