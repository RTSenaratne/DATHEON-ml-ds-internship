# Task 4: Product Review Sentiment Classification

## Objective

Classify product reviews as positive or negative using text features.

## Files

- `ask_04_sentiment_tfidf.ipynb` — text cleaning, TF-IDF vectorization, model training, evaluation, and custom phrase predictions.
- `sentiment_reviews.csv` — sample review records with sentiment labels.

## Approach

The notebook keeps positive and negative reviews, maps labels to binary values, lowercases and cleans text, removes English stopwords while retaining negation words, and lemmatizes the remaining tokens. It transforms text into unigram and bigram TF-IDF features and trains Multinomial Naive Bayes and Logistic Regression. It also defines a helper to predict sentiment for a custom phrase.

## Evaluation note

The supplied sample is very small. In the saved run, only two examples were in the test split, and both classifiers recorded **0.00 accuracy**. The custom phrase demonstration also labeled a negative example as positive. These results show that the current sample and split are insufficient for reliable evaluation; they should not be interpreted as production performance.

## Run

From this folder, open `ask_04_sentiment_tfidf.ipynb` in Jupyter and run the cells from top to bottom. The notebook expects `sentiment_reviews.csv` in the same folder and downloads the required NLTK resources in its first cell.

**Libraries:** nltk, pandas, scikit-learn.
