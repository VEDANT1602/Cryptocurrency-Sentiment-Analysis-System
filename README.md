# Sentiment labels for short cryptocurrency comments

This notebook uses eight example comments to exercise a three-class DistilBERT classifier. With the built-in data, six comments go into training and two into evaluation. A single changed prediction would move accuracy by 50 percentage points. That makes the fixture useful for checking the pipeline and far too small for a claim about market sentiment. [Inspect the examples and split](Cryptocurrency%20Sentiment%20Analysis%20System.ipynb).

The model reads one comment at a time and assigns negative, neutral or positive sentiment. The default input comes entirely from the examples in the cell. There is no live feed, price history or trading target.

When `crypto_tweets.csv` exists in the working directory, the notebook uses its `tweet` and `sentiment` columns. Otherwise it writes the eight sample rows there. The artifact is an archived training example with no retained checkpoint or reported test result. In the original reporting call, a two-row split can omit a class, so a three-name classification report needs explicit class IDs (`labels=[0, 1, 2]`).

