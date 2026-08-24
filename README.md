# 🎬 CineMatch — Movie Recommender System

CineMatch is a **content-based movie recommendation system** built with Python and Scikit-learn. It analyzes movie genres and user-generated tags from the **MovieLens dataset**, converts the text features into numerical representations using **TF-IDF**, and recommends the top 10 most similar movies using **cosine similarity**.

The project includes an interactive **Gradio web interface** and Matplotlib visualizations for exploring recommendation similarity and genre distribution.

---

## ✨ Features

- 🎥 Select from **9,742 movies** in the MovieLens dataset
- 🧠 Content-based recommendation using **TF-IDF**
- 🔎 Uses movie genres and user-generated tags as features
- 🎯 Generates the **top 10 similar movies**
- 📊 Displays similarity scores for recommendations
- 📈 Visualizes recommendation similarity using Matplotlib
- 🎭 Visualizes genre distribution among recommended movies
- 🖥️ Interactive Gradio web interface
- ⚡ Uses Scikit-learn's `NearestNeighbors` with cosine distance

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Core programming |
| 📊 Pandas | Data loading and preprocessing |
| 🔢 NumPy | Numerical operations |
| 🧠 Scikit-learn | TF-IDF and similarity-based recommendation |
| 🎨 Gradio | Interactive web interface |
| 📈 Matplotlib | Data visualization |
| 🎬 MovieLens | Movie metadata and user-generated tags |

---

## 🧠 How It Works

The recommendation pipeline follows:

```text
MovieLens Dataset
       ↓
Data Preprocessing
       ↓
Genres + User Tags
       ↓
TF-IDF Vectorization
       ↓
Movie Feature Vectors
       ↓
Cosine Distance / Similarity
       ↓
Nearest Neighbors
       ↓
Top 10 Movie Recommendations
       ↓
Gradio Interface + Matplotlib Analytics
