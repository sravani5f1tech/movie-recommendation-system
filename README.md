# 🎬 Movie Recommendation System (Content-Based)

This project is a **Content-Based Movie Recommendation System** built using the TMDB 5000 movie dataset. It recommends movies based on similarity of content such as genres, cast, crew, keywords, and overview.

---

## 🚀 Project Overview

The system suggests movies similar to a given movie using Natural Language Processing (NLP) techniques and Machine Learning concepts.

It follows these steps:

1. Data Collection (TMDB dataset)
2. Data Preprocessing and Cleaning
3. Feature Engineering (Genres, Cast, Crew, Keywords, Overview)
4. Text Processing (Stemming, Tokenization)
5. Vectorization using Bag of Words (CountVectorizer)
6. Similarity Calculation using Cosine Similarity
7. Recommendation Generation

---

## 🧠 Tech Stack

- Python 🐍
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Machine Learning (NLP techniques)

---

## 📊 Dataset

- TMDB 5000 Movies Dataset
- Includes:
  - Movies data
  - Credits data (cast & crew)

---

## ⚙️ How It Works

- All movie features are combined into a single "tags" column.
- Text is cleaned and stemmed using Porter Stemmer.
- CountVectorizer converts text into numerical vectors.
- Cosine Similarity is used to measure how similar movies are.
- Top 5 similar movies are recommended.

---

