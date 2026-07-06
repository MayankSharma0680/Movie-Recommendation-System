# Movie Recommender System 🎬

An end-to-end machine learning web application that recommends movies based on content similarity. The project utilizes natural language processing (NLP) to analyze movie metadata, a high-performance FastAPI backend to serve recommendations, and a clean, interactive Streamlit frontend for user exploration.

## 🚀 Features
- **Smart Recommendations:** Uses TF-IDF vectorization and Cosine Similarity to recommend movies based on genres, descriptions, and keywords.
- **Dynamic Frontend:** An intuitive UI built with Streamlit allowing users to search and select movies smoothly.
- **Robust Backend API:** Powered by FastAPI for rapid, asynchronous data serving.
- **Live Metadata Integration:** Fetches real-time movie details and posters dynamically via the TMDB (The Movie Database) API.

## 🛠️ Tech Stack
- **Machine Learning & Data:** `pandas`, `numpy`, `scikit-learn` (TF-IDF, Cosine Similarity), `scipy`
- **Backend API:** `FastAPI`, `Uvicorn`, `HTTPX` (Async requests)
- **Frontend UI:** `Streamlit`
- **Environment Management:** `python-dotenv`

## 📦 Installation & Setup

### Prerequisites
- Python 3.11 or 3.12 (Recommended)
- A TMDB API Key (Get one from [The Movie Database](https://www.themoviedb.org/))

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/movie-recommender.git](https://github.com/your-username/movie-recommender.git)
cd movie-recommender
