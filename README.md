# Sentiment classification with ten example posts

[Twitter_Sentiment.ipynb](Twitter_Sentiment.ipynb) follows a short text sample from raw input to a predicted label. All ten examples are written into the notebook. No Twitter account, API key or CSV is needed.

## Follow one example

Find the post about the iPhone camera. Compare its original text with `Cleaned_Tweet` to see what happens to the hashtag. Then inspect the TextBlob polarity label and the words left after vectorization.

1. Regular expressions remove mentions, URLs and punctuation.
2. TextBlob supplies positive, neutral or negative labels. A count plot and word cloud summarize the sample.
3. CountVectorizer produces word counts for a multinomial Naive Bayes classifier.

## Run

Use an activated Python environment in this directory.

```bash
python -m pip install -r requirements.txt notebook
python -m notebook Twitter_Sentiment.ipynb
```

Run cells in order. The notebook also includes a package installation cell for TextBlob and WordCloud. Skip it if both packages are already available.

## What the score means

The two held-out posts measure agreement with automatic labels on a tiny sample. The vocabulary also sees all ten posts before the split. For a meaningful evaluation, collect independently labelled text, split first and fit the vocabulary on training posts only.
