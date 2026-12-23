# SMS Spam Classifier

Classifies SMS messages as spam or ham (normal) using Python and scikit-learn.

## Steps
1. Load the data and remove duplicate messages
2. Split it into 80% training and 20% test data
3. Turn the messages into word counts (CountVectorizer)
4. Train a Naive Bayes model
5. Evaluate it on messages it has never seen

## Results on 1,035 test messages
- Accuracy: 98.1%
- Spam precision: 95.1%
- Spam recall: 89.3%

About 87% of the messages are ham, so accuracy alone is
misleading. Precision and recall show the real quality.

## Possible improvements
- Compare with other models, such as Logistic Regression
- Try TF-IDF instead of word counts
- Catch more of the missed spam

## Dataset
SMS Spam Collection, Almeida & Hidalgo,
UCI Machine Learning Repository (CC BY 4.0)