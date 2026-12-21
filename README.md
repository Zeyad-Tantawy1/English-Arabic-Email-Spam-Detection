# 📧 English & Arabic Phishing / Spam Email Detection

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-NLP-154F5B) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Detects spam and phishing emails in **two languages**, comparing five classical models on TF-IDF features with recurrent neural networks.

## 📊 Results

| Model | English accuracy | Arabic accuracy |
|---|---|---|
| **Random Forest** | **98.7%** | 96.0% |
| **SVM** | 98.2% | **98.8%** |
| GRU | 98.2% | 89.6% |
| LSTM | 98.1% | 93.6% |
| Logistic Regression | 96.5% | 92.4% |
| KNN | 96.4% | 96.4% |
| Naive Bayes | 95.6% | 94.8% |

Data: **193,852 English emails** (155,081 train / 38,771 test) and **1,250 Arabic emails** (1,000 / 250).
Classical models on TF-IDF features beat the deep models on the small Arabic set.

## ⚙️ How it works

1. **Cleaning:** punctuation and stop-word removal (NLTK English and Arabic stop-word lists).
2. **Classical models:** TF-IDF vectors → Logistic Regression, Random Forest, KNN, Multinomial Naive Bayes, SVM.
3. **Deep models:** tokenised, padded sequences (length 100) → `Embedding` + LSTM or GRU layers (a 1-D CNN
   architecture is also defined).
4. Accuracy compared per language.

## 📁 Data

Put the two datasets in `data/`:
* `data/spam_Emails_data.csv` — English spam/ham emails (columns: label, text)
* `data/Arabic Phishing and Legitimate emails - Fully Dataset.xlsx` — Arabic phishing vs legitimate emails

## 🚀 Run it

```bash
pip install pandas scikit-learn tensorflow nltk openpyxl opencv-python jupyter
jupyter notebook "English_Arabic_Email_Spam_Detection.ipynb"
```

---

Built by **Zeyad Tantawy** · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
