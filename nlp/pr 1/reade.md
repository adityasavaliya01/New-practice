# Airline Tweet Sentiment Analyzer

## Project Overview

The **Airline Tweet Sentiment Analyzer** is an NLP and Machine Learning project that analyzes airline-related tweets and classifies their sentiment into three categories:

- **Positive** – Tweets expressing satisfaction, appreciation, or a positive experience.
- **Negative** – Tweets expressing complaints, dissatisfaction, or a negative experience.
- **Neutral** – Tweets containing factual or non-opinionated information.

The project uses the Twitter US Airline Sentiment dataset (`Tweets.csv`) to understand customer opinions about different airlines and build a sentiment classification model.

The main objective is to understand the complete Natural Language Processing workflow, from raw text preprocessing to feature extraction, model training, evaluation, and deployment preparation.

## Objectives

- Understand the fundamentals and applications of NLP.
- Perform Exploratory Data Analysis (EDA) on airline tweets.
- Clean and preprocess text using Regular Expressions.
- Perform tokenization and stop-word removal.
- Analyze vocabulary and word frequency.
- Implement heuristic and VADER sentiment analysis.
- Extract text features using Bag of Words, TF-IDF, and Word2Vec.
- Train and compare different Machine Learning models.
- Evaluate model performance using classification metrics.
- Perform Part-of-Speech (POS) tagging.
- Save and reload the trained sentiment analysis pipeline.
- Prepare a sentiment analyzer application using Streamlit.

## Dataset

**Dataset:** Twitter US Airline Sentiment

**File:** `Tweets.csv`

The dataset contains airline-related tweets labeled with their corresponding sentiment.

### Sentiment Categories

| Sentiment | Description |
|---|---|
| Negative | Customer complaints or dissatisfaction |
| Neutral | Factual or neutral statements |
| Positive | Customer satisfaction or appreciation |

### Dataset Distribution

The dataset contains the following sentiment distribution:

| Sentiment | Tweet Count | Percentage |
|---|---:|---:|
| Negative | 9,080 | 62.94% |
| Neutral | 3,057 | 21.19% |
| Positive | 2,290 | 15.87% |

The dataset is imbalanced, with negative tweets forming the largest category.

## Technologies and Libraries Used

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK
- VADER Sentiment
- Gensim
- Joblib
- Streamlit

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

The dataset was explored to understand:

- Dataset structure and information
- Sentiment distribution
- Tweet distribution across airlines
- Tweet length statistics
- Common words in different sentiment categories
- Challenges associated with real-world tweets

**Output:**
- Dataset summaries
- Sentiment distribution tables and visualizations
- Word frequency analysis
- Tweet length statistics

### 2. Text Cleaning and Preprocessing

Tweets contain URLs, usernames, hashtags, punctuation, numbers, and unnecessary whitespace.

The text cleaning process includes:

- Removing URLs
- Removing Twitter usernames
- Handling hashtags
- Removing numbers
- Removing punctuation
- Converting text to lowercase
- Removing extra whitespace
- Tokenization
- Stop-word removal

**Output:**

Raw tweets are converted into cleaned text suitable for NLP and Machine Learning.

### 3. Sentiment Analysis Using Different Approaches

Three sentiment analysis approaches were explored:

#### Heuristic Approach

A rule-based method using positive and negative sentiment word dictionaries to classify tweets.

#### VADER Sentiment Analysis

A lexicon-based sentiment analysis approach designed to analyze sentiment in social media text.

#### Machine Learning Approach

A supervised classification approach using labeled tweets to train sentiment prediction models.

**Output:**

The approaches generate sentiment predictions for tweets and are evaluated against the actual sentiment labels.

### 4. Feature Extraction

Different techniques were used to convert text into numerical features.

#### Bag of Words (BoW)

Represents text using word occurrence or frequency.

#### TF-IDF

Assigns importance to words based on their frequency in a document and across the dataset.

#### N-Grams

Unigrams and bigrams were used to capture individual words and two-word combinations.

#### Word2Vec

CBOW and Skip-gram models were trained to learn word embeddings.

The Skip-gram model was selected for further exploration and document vector generation.

**Output:**
- BoW matrices
- TF-IDF feature matrices
- Vocabulary statistics
- N-gram analysis
- Word embedding similarity results
- Word vector visualizations

### 5. Machine Learning Models

The following models were trained and compared:

- BoW + Multinomial Naive Bayes
- BoW + Logistic Regression
- TF-IDF Unigrams + Logistic Regression
- TF-IDF Unigrams and Bigrams + Logistic Regression
- Averaged Word2Vec + Logistic Regression

The models were evaluated using:

- Accuracy
- Macro-F1 Score
- Precision for the negative sentiment class
- Recall for the positive sentiment class
- Training time

### 6. POS Tagging

Part-of-Speech tagging was performed using NLTK to identify grammatical categories such as nouns, verbs, adjectives, and adverbs.

The project also includes:

- POS tagging of sample tweets
- POS distribution by sentiment
- Analysis of positive and negative adjectives
- POS-filtered text classification

### 7. Model Saving and Prediction

The trained TF-IDF and Logistic Regression pipeline was saved using Joblib.

The saved model was reloaded and tested on new tweets.

**Output:**

The model predicts the sentiment of a new tweet and provides prediction probabilities for the sentiment classes.

## Model Performance

The following results were obtained from the model comparison experiment.

| Feature Extraction | Classifier | Accuracy | Macro-F1 |
|---|---|---:|---:|
| TF-IDF Unigrams + Bigrams | Logistic Regression | 0.7963 | 0.7510 |
| TF-IDF Unigrams | Logistic Regression | 0.7713 | 0.7291 |
| BoW | Logistic Regression | 0.7595 | 0.7182 |
| BoW | Multinomial Naive Bayes | 0.7769 | 0.6995 |
| Averaged Word2Vec | Logistic Regression | 0.7315 | 0.6788 |

### Best Performing Model

**TF-IDF Unigrams + Bigrams with Logistic Regression**

- Accuracy: 79.63%
- Macro-F1 Score: 0.7510
- Negative Sentiment Precision: 0.8893
- Positive Sentiment Recall: 0.7555

This model achieved the highest Macro-F1 score among the evaluated Machine Learning models.

## Cross-Validation Results

The best TF-IDF pipeline was evaluated using 5-fold Stratified Cross-Validation.

| Evaluation | Macro-F1 |
|---|---:|
| 5-Fold Cross-Validation Mean | 0.7381 |
| Cross-Validation Standard Deviation | 0.0091 |
| Test Set | 0.7510 |

The difference between the cross-validation mean and test-set Macro-F1 was 0.0129.

The relatively small difference indicates that the model's performance was reasonably consistent across the cross-validation folds and the test set.

## Comparison of NLP Approaches

The notebook also compared heuristic and VADER sentiment analysis.

| Approach | Macro-F1 |
|---|---:|
| Heuristic | 0.5122 |
| VADER | 0.5146 |

VADER performed slightly better than the heuristic approach, but both achieved lower Macro-F1 scores than the trained Machine Learning model.

This demonstrates the advantage of learning sentiment patterns from labeled data rather than relying only on predefined sentiment rules.

## POS-Filtered Feature Comparison

The full-text TF-IDF model was compared with a POS-filtered TF-IDF model.

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Full Text TF-IDF | — | 0.7510 |
| POS-Filtered TF-IDF | 0.6968 | 0.6349 |

The POS-filtered model performed worse than the full-text model.

This indicates that removing words based on their grammatical categories may discard useful sentiment information. In this experiment, using the full cleaned text provided better classification performance.

## Output and Results

The notebook generates several outputs during execution:

### 1. Exploratory Data Analysis

- Sentiment distribution charts
- Airline-wise sentiment analysis
- Tweet length statistics
- Most frequent words
- Positive and negative word frequency plots

### 2. Text Preprocessing

- Raw and cleaned tweet comparisons
- Tokenized tweet output
- Stop-word removal results
- Vocabulary statistics

### 3. Feature Extraction

- Bag of Words matrices
- TF-IDF values
- N-gram frequency tables
- Word2Vec similarity results
- Word embedding visualizations

### 4. Model Evaluation

- Model comparison table
- Accuracy and Macro-F1 scores
- Classification reports
- Confusion matrix heatmap
- Macro-F1 comparison chart
- Cross-validation results

### 5. Error Analysis

The best pipeline was used to analyze misclassified tweets.

The notebook identified **588 misclassified tweets** in the test set.

The error analysis includes:

- Original tweet text
- Cleaned tweet text
- Actual sentiment
- Predicted sentiment
- Prediction probability
- Misclassification patterns

### 6. Sentiment Prediction

The saved model was tested on new example tweets.

| Tweet | Predicted Sentiment |
|---|---|
| I love the friendly airline staff | Positive |
| My flight was cancelled and the service was terrible | Negative |
| The aircraft arrived on time | Negative |

The first two predictions were correct for the intended sentiment. The third tweet was incorrectly classified as negative, even though it expresses a neutral statement.

This demonstrates that the model can make incorrect predictions on unseen text and should not be considered perfectly accurate.

## Key Observations

1. **Negative sentiment dominates the dataset.** Approximately 62.94% of the tweets are negative, indicating that customer complaints are more common in this dataset.

2. **TF-IDF with unigrams and bigrams performed best.** It achieved the highest Macro-F1 score of 0.7510 among the evaluated Machine Learning models.

3. **Bigrams improved classification performance.** TF-IDF with unigrams and bigrams achieved a Macro-F1 of 0.7510, compared with 0.7291 for TF-IDF unigrams.

4. **Machine Learning outperformed rule-based approaches.** Logistic Regression with TF-IDF features performed substantially better than heuristic and VADER sentiment analysis in this experiment.

5. **Word2Vec performed less effectively in this experiment.** Averaged Word2Vec with Logistic Regression achieved a Macro-F1 score of 0.6788, lower than the best TF-IDF model.

6. **POS filtering reduced performance.** The POS-filtered model achieved a Macro-F1 score of 0.6349, showing that grammatical filtering removed useful information for sentiment classification.

7. **Cross-validation showed reasonable consistency.** The 5-fold cross-validation Macro-F1 mean was 0.7381, with a standard deviation of 0.0091.

8. **Some tweets are difficult to classify correctly.** Tweets containing sarcasm, mixed sentiment, ambiguous wording, or context-dependent expressions can lead to incorrect predictions.

9. **Prediction probabilities provide additional information.** The model can display the probability associated with each sentiment class, helping users understand the model's confidence in its prediction.

## Streamlit Application

The notebook includes a plan for an **Airline Tweet Sentiment Analyzer** application using Streamlit.

The planned application includes:

- Text input for airline-related tweets
- Example tweets
- Sentiment analysis approach selection
- Predict button
- Cleaned tweet display
- Predicted sentiment
- Class probability visualization for the Machine Learning model
- Expandable POS tagging results

The application is intended to provide an interactive interface for analyzing the sentiment of airline tweets.

## Conclusion

In this project, I developed an Airline Tweet Sentiment Analyzer using Natural Language Processing and Machine Learning.

I explored text preprocessing, tokenization, stop-word removal, sentiment analysis, feature extraction, Word2Vec embeddings, and POS tagging.

I implemented and compared heuristic, VADER, and Machine Learning approaches. Among the evaluated Machine Learning models, TF-IDF with unigrams and bigrams combined with Logistic Regression achieved the best performance, with an accuracy of 79.63% and a Macro-F1 score of 0.7510.

The project also included cross-validation, error analysis, model saving, and prediction on new tweets.

Overall, this project helped me understand the complete NLP workflow, from raw text processing to model evaluation and deployment preparation.

## Future Improvements

- Improve classification of neutral sentiment.
- Handle sarcasm and context-dependent expressions more effectively.
- Experiment with advanced NLP models such as LSTM, BiLSTM, and BERT.
- Apply additional techniques to address class imbalance.
- Improve model performance through hyperparameter tuning.
- Complete and deploy the Streamlit application.
- Add more real-time airline tweet analysis features.
