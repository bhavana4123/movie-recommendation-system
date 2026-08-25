# 🎬 Movie Recommendation System

A content-based movie recommender system built with Python and Streamlit. Select a movie you like, and the app suggests 5 similar movies — complete with posters fetched live from The Movie Database (TMDB) API.

## How It Works

The recommender uses **content-based filtering**:

1. Movie metadata (genres, keywords, cast, crew, and overview) from the TMDB 5000 dataset is combined into a single "tags" string for each movie.
2. These tags are vectorized using `CountVectorizer` (bag-of-words).
3. **Cosine similarity** is computed between every pair of movies, producing a similarity matrix.
4. When a user picks a movie, the app looks up its row in the similarity matrix, sorts other movies by similarity score, and returns the top 5 closest matches.
5. Posters for the recommended movies are fetched in real time from the TMDB API.

All of the data preparation and model-building steps live in the Jupyter notebook; the trained artifacts are saved as pickle files and loaded directly by the Streamlit app for fast recommendations.

## Project Structure

```
movie-recommendation-system/
├── app.py                          # Streamlit web app
├── movie-recommender-system.ipynb  # Data cleaning, feature engineering & model building
├── tmdb_5000_movies.csv            # Raw TMDB movies dataset
├── tmdb_5000_credits.csv           # Raw TMDB cast & crew dataset
├── movie_dict.pkl                  # Preprocessed movie data (used by app.py)
├── movie_list.pkl                  # Preprocessed movie list
└── similarity.pkl                  # Precomputed cosine similarity matrix
```

## Tech Stack

- **Python**
- **Streamlit** – web app interface
- **Pandas** – data handling
- **scikit-learn** – vectorization & cosine similarity
- **Requests** – TMDB API calls
- **TMDB API** – movie posters

## Setup & Installation

1. Clone the repository
   ```bash
   git clone https://github.com/bhavana4123/movie-recommendation-system.git
   cd movie-recommendation-system
   ```

2. Install dependencies
   ```bash
   pip install streamlit pandas requests scikit-learn nltk
   ```

3. Add your TMDB API key as an environment variable (recommended over hardcoding it):
   ```bash
   export TMDB_API_KEY="your_api_key_here"
   ```
   Get a free key at [themoviedb.org](https://www.themoviedb.org/settings/api).

4. Run the app
   ```bash
   streamlit run app.py
   ```

5. Open the local URL Streamlit prints (usually `http://localhost:8501`) in your browser.

## Usage

- Select a movie from the dropdown.
- Click **Recommend**.
- View 5 similar movies with their posters.

## Dataset

This project uses the [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata), which includes metadata for 5,000 movies from The Movie Database.

## Notes

- The similarity matrix and preprocessed data are precomputed and stored as `.pkl` files, so the app doesn't need to retrain anything on startup.
- To rebuild the model on updated data, rerun the notebook (`movie-recommender-system.ipynb`) to regenerate the pickle files.

## License

No license specified yet — consider adding one (e.g., MIT) if you'd like others to freely reuse this code.
