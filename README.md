# Sentiment labels for eight cryptocurrency comments

The old random split put both neutral comments in the test set. DistilBERT had never seen that label during training. The [notebook](Cryptocurrency%20Sentiment%20Analysis%20System.ipynb) now trains on five distinct comments and holds out one positive, one neutral and one negative. It compares its predictions with the most frequent training label on those same three comments.

In the pinned CPU run, the classifier called all three held-out comments positive. It and the training-majority baseline each got one of three right. One prediction moves accuracy by 33 percentage points. The three extra comments at the end exercise inference and have no reference labels. On a larger CSV the split keeps at least one example of each label on each side. Duplicate comments are collapsed before splitting, and conflicting labels on the same comment stop the run.

On Python 3.11, install the tested dependencies with `python -m pip install -r requirements.txt`, then run the notebook in a fresh directory. It downloads a pinned DistilBERT checkpoint on first use and writes the eight sample comments to `crypto_tweets.csv` if the file is missing. A replacement CSV needs `tweet` and `sentiment` columns and the labels `Negative`, `Neutral` or `Positive`. This exercise has no market feed or price target.
