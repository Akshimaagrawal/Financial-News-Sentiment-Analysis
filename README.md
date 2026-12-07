# Financial News Sentiment Analysis

### Sentiment Classification using Pretrained FinBERT and TF-IDF + Logistic Regression

## 📌 Project Overview

This project focuses on analyzing financial news headlines and identifying their sentiment using Natural Language Processing (NLP) and Machine Learning techniques.

Two approaches are implemented and compared:

1. **FinBERT:** A pretrained BERT-based language model specifically designed for financial text.
2. **TF-IDF + Logistic Regression:** A traditional machine learning baseline for text classification.

The objective is to explore how domain-specific transformer models perform compared to traditional machine learning approaches in financial sentiment analysis.

## 🎯 Objectives

- Analyze sentiment in financial news.
- Apply NLP techniques to financial text.
- Implement a pretrained FinBERT model.
- Build a TF-IDF + Logistic Regression baseline.
- Compare the performance of both approaches.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas & NumPy
- Scikit-learn
- Hugging Face Transformers
- FinBERT
- Matplotlib & Seaborn

## ⚙️ Methodology

### 1. Data Preprocessing
- Loading and exploring financial news data.
- Cleaning and preparing text.
- Processing news headlines for sentiment classification.

### 2. FinBERT Model

FinBERT is a pretrained BERT model adapted for financial language. It is used to understand financial context and classify news sentiment.

### 3. TF-IDF + Logistic Regression

- TF-IDF converts textual data into numerical feature representations.
- Logistic Regression is used as a baseline classification algorithm.
- The model provides a traditional machine learning approach for comparison.

## 📊 Model Evaluation

The models are evaluated using standard classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 📈 Model Comparison

The project compares a domain-specific transformer model (FinBERT) against a traditional machine learning pipeline (TF-IDF + Logistic Regression).

Detailed evaluation results can be found in the Jupyter Notebook.

## 📂 Project Structure

```text
Financial-News-Sentiment-Analysis/
│
├── Financial_News_Sentiment_Analysis.ipynb
│
├── README.md
│
└── requirements.txt
```

## 🚀 How to Run

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Financial-News-Sentiment-Analysis
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open and execute the project notebook.
   ## 📊 Experimental Results

The performance of FinBERT was compared with a traditional machine learning approach using TF-IDF and Logistic Regression.

### Model Performance Comparison

| Evaluation Metric | FinBERT | TF-IDF + Logistic Regression |
|---|---:|---:|
| Accuracy | 96.90% | 86.50% |
| Macro F1-Score | 0.9593 | 0.8056 |

### Dataset Information

- Total Samples: 2,259
- Training/Reference Samples: 1,807
- Testing Samples: 452

### Key Findings

- FinBERT achieved higher classification accuracy than the traditional machine learning baseline.
- The domain-specific pretrained transformer model demonstrated strong performance in financial sentiment classification.
- TF-IDF + Logistic Regression provided a useful baseline for comparison.

### Important Limitation

These results are based on the Financial PhraseBank dataset and the notebook's evaluation split. Potential overlap with FinBERT's pretraining data means that performance on completely independent financial news should be evaluated separately.

## 📊 Project Visualizations

### 1. Financial News Sentiment Distribution

This visualization represents the distribution of positive, negative, and neutral financial news samples.

![Sentiment Distribution](images/sentiment_distribution.png)

### 2. Model Performance Comparison

Comparison of FinBERT and TF-IDF + Logistic Regression based on accuracy and macro F1-score.

![Model Performance](images/model_performance_comparison.png)

### 3. Confusion Matrix Comparison

Confusion matrices showing the classification performance of both models across sentiment categories.

![Confusion Matrix](images/confusion_matrix_comparison.png)

## 👩‍💻 Author

**Akshima Agrawal**

GitHub: [Akshimaagrawal](https://github.com/Akshimaagrawal)

---

*This project explores the application of Natural Language Processing and Machine Learning in financial text analysis.*
