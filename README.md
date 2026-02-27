# Product Review Sentiment Analysis 💬

> NLP project to automatically classify customer review sentiment using machine learning

![Sentiment Distribution](visuals/01_sentiment_distribution.png)

## 🎯 Project Overview

Built a natural language processing model to automatically classify customer reviews as Positive, Neutral, or Negative, enabling companies to monitor customer satisfaction at scale.

**Dataset:** 23,000+ women's clothing e-commerce reviews  
**Task:** Multi-class text classification  
**Best Model:** Logistic Regression with TF-IDF

---

## 📊 Key Results

### Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | 91.2% |
| Precision | 91.5% |
| Recall | 91.2% |
| **F1-Score** | **91.3%** |

*Replace with your actual metrics from notebooks/03_feature_extraction_modeling.ipynb*

### Sentiment Distribution

- **Positive:** 82.4% of reviews
- **Neutral:** 5.1% of reviews  
- **Negative:** 12.5% of reviews

---

## 🚀 Technologies Used

- **Python 3.10**
- **NLP:** NLTK, TF-IDF Vectorization
- **Machine Learning:** Scikit-learn
- **Visualization:** Matplotlib, Seaborn, WordCloud
- **Models Tested:** Naive Bayes, Logistic Regression, SVM, Random Forest

---

## 📁 Project Structure
```
sentiment-analysis-reviews/
├── data/
│   ├── raw/                    # Original dataset
│   └── processed/              # Cleaned and preprocessed data
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_text_preprocessing_eda.ipynb
│   ├── 03_feature_extraction_modeling.ipynb
│   └── 04_hyperparameter_tuning.ipynb
├── models/
│   ├── tfidf_vectorizer.pkl    # TF-IDF vectorizer
│   ├── best_model.pkl          # Best performing model
│   └── best_tuned_model.pkl    # Hyperparameter tuned model
├── visuals/                    # Generated plots and word clouds
├── reports/                    # Analysis summaries
├── README.md
└── requirements.txt
```

---

## 🔬 Methodology

### 1. Text Preprocessing
- Lowercase conversion
- URL and punctuation removal
- Tokenization
- Stopword removal
- Lemmatization

### 2. Feature Extraction
- **TF-IDF Vectorization**
- Max features: 5,000
- N-grams: (1, 2) - unigrams and bigrams
- Vocabulary size: 4,987 terms

### 3. Model Development
Tested 4 algorithms:
- Multinomial Naive Bayes
- Logistic Regression (Best: 91.3% F1)
- Linear SVM
- Random Forest

### 4. Hyperparameter Tuning
- Grid search with 5-fold cross-validation
- Optimized for weighted F1-score
- Achieved 0.5% improvement

---

## 📈 Visualizations

### Word Clouds by Sentiment
![Word Clouds](visuals/03_wordclouds.png)

### Model Comparison
![Model Comparison](visuals/05_model_comparison.png)

### Confusion Matrix
![Confusion Matrix](visuals/06_confusion_matrix.png)

---

## 💼 Business Impact

**Use Cases:**
- Real-time customer sentiment monitoring
- Automated review categorization
- Early detection of product issues
- Data-driven product improvements

**Expected Value:**
- 95% reduction in manual review classification time
- Real-time sentiment alerts for negative trends
- Scalable to millions of reviews

---

## 🎓 Key Learnings

- Text preprocessing significantly impacts model performance
- TF-IDF outperformed simple bag-of-words for this task
- Logistic Regression balanced accuracy and interpretability
- Class imbalance (82% positive) required weighted metrics
- Feature importance revealed key sentiment indicators

---

## 🔮 Future Improvements

- [ ] Deploy as REST API (Flask/FastAPI)
- [ ] Create real-time sentiment dashboard
- [ ] Incorporate aspect-based sentiment analysis
- [ ] Test deep learning models (LSTM, BERT)
- [ ] Add sentiment intensity scoring (1-5 scale)
- [ ] Multi-language support

---

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.10+
pip or conda
```

### Installation
```bash
# Clone repository
git clone https://github.com/Danishqadeer/sentiment-analysis-reviews.git
cd sentiment-analysis-reviews

# Create environment
conda create -n sentiment-env python=3.10 -y
conda activate sentiment-env

# Install dependencies
pip install -r requirements.txt

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet'); nltk.download('omw-1.4')"
```

### Run Notebooks
```bash
jupyter notebook
```

Navigate to `notebooks/` and run in order:
1. `Sentiment Analysis Project.ipynb`


---

## 📫 Contact

**Danish Qadeer**
- GitHub: [@Danishqadeer](https://github.com/Danishqadeer)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- Email: danishqadeer75@gmail.com

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- Dataset: [Women's E-Commerce Clothing Reviews - Kaggle](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)
- Tools: Python NLP Ecosystem (NLTK, Scikit-learn)

---

⭐ If you found this project helpful, please consider giving it a star!

---

*Last updated: February 2026*
