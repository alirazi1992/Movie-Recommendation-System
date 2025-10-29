# 🎬 Day 9 — Movie Recommendation System  
**Series:** 30 Days – 30 Data Science Projects  
**Author:** Ali Razi  

This project implements a **Movie Recommendation System** using **Item-Based Collaborative Filtering**, with a **genre-based TF-IDF backup recommender** for cold-start situations.  
The system is trained on the **MovieLens (ml-latest-small)** dataset and demonstrates end-to-end recommendation logic, from similarity computation to evaluation and visualization.

---

## 📦 Dataset

We use the official **MovieLens ml-latest-small** dataset.

If the dataset isn't already available, the notebook automatically downloads and extracts it.

https://grouplens.org/datasets/movielens/


**Files Used**

| File        | Description                                       |
|-------------|---------------------------------------------------|
| `ratings.csv` | User ratings (userId, movieId, rating, timestamp) |
| `movies.csv`  | Titles + genres for each movie                    |

---

## 🎯 Objectives

- Build a **User–Item Rating Matrix**
- Compute **movie-to-movie cosine similarity**
- Recommend **Top-N similar movies** to a given movie
- Apply **popularity + co-rating thresholds** to improve recommendation quality
- Visualize rating & popularity statistics
- Implement **TF-IDF Genre Similarity Recommender** for cold-start handling
- Prepare the pipeline for future enhancements (SVD, hybrid modeling)

---

## 🧠 Methods Used

| Technique | Purpose |
|----------|---------|
| Item-Based Collaborative Filtering | Recommend movies based on similar users' ratings |
| Cosine Similarity | Compare movie rating vectors |
| TF-IDF on Genres | Compute genre similarity for cold-start movies |
| Visualization (Matplotlib) | Explore & validate rating/popularity patterns |

---

## 🧩 Genre-Based Backup Recommender (Cold-Start)

When a movie has few/no ratings, collaborative filtering alone may fail.  
So we compute:

