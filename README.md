# 🎬 Movie Recommender System — Content-Based Recommendation using NLP

Welcome to the **Movie Recommender System**, a powerful AI-driven app that suggests movies similar to the one you love 🎥.  
This project uses **Natural Language Processing (NLP)** and **Machine Learning** techniques to analyze movie metadata and recommend the **Top 5 similar movies** based on content similarity.

---

## 🚀 Project Overview

This project demonstrates how **data science and NLP** can be used to build an intelligent recommendation engine.

### 🔍 Objective
To recommend movies that are **similar in genre, storyline, keywords, and cast** to a movie selected by the user.

### ⚙️ How it Works
1. The model reads and processes the **TMDB 5000 Movies Dataset** from Kaggle.  
2. Using **Bag of Words (BoW)** and **Count Vectorization**, the text data (overview, cast, genres, keywords) is converted into numerical vectors.  
3. The **Cosine Similarity** metric is applied to calculate the closeness between movies.  
4. Given a movie title, the system returns the **Top 5 most similar movies**.

---

## 🧠 Tech Stack

| Category | Tools & Libraries |
|-----------|-------------------|
| **Programming Language** | Python 🐍 |
| **Frontend** | Streamlit |
| **Data Processing** | Pandas, NumPy |
| **NLP** | NLTK (Natural Language Toolkit) |
| **Feature Extraction** | Bag of Words, CountVectorizer |
| **Similarity Metric** | Cosine Similarity |
| **Dataset** | TMDB 5000 Movies Dataset (from Kaggle) |

---

## 📂 Project Structure

├── main.ipynb # Model training and data preprocessing
├── app.py # Streamlit frontend for movie recommendation
├── similarity.pkl # Precomputed similarity matrix (model output)
├── movies.pkl # Cleaned and processed movie data
├── tmdb_5000_movies.csv# Raw dataset from Kaggle
└── README.md # Project documentation


---

## 🧩 Key Features

✅ **Content-Based Recommendation** – No user history needed; purely content-driven.  
✅ **Real-Time Suggestions** – Instantly get 5 movie recommendations.  
✅ **Interactive UI** – Built using Streamlit for easy user interaction.  
✅ **NLP-Powered** – Uses text tokenization, stemming, and vectorization.  
✅ **Preprocessed Dataset** – Cleaned and structured TMDB dataset for efficient results.

---

## 💡 Workflow

1. **Data Cleaning** – Removed nulls, duplicates, and unnecessary columns.  
2. **Feature Engineering** – Combined `overview`, `cast`, `crew`, `keywords`, and `genres` into a single text feature.  
3. **Vectorization** – Applied Bag of Words model using `CountVectorizer`.  
4. **Similarity Computation** – Used `cosine_similarity` to compute similarity scores.  
5. **Recommendation Engine** – Retrieved Top 5 most similar movies for any input.  
6. **Frontend** – Streamlit app to display recommendations interactively.

---

## 📊 Example Output

**Input Movie:** `Avatar`  
**Recommended Movies:**
1. Guardians of the Galaxy  
2. John Carter  
3. The Fifth Element  
4. Star Trek Beyond  
5. Jupiter Ascending  

---

### 🔧 Requirements
Install the dependencies:
```bash
pip install -r requirements.txt

streamlit run app.py

