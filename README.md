# 🎶 Tamil Music Recommendation System

A simple content-based music recommender built using **Python**, **Pandas**, and **Scikit-learn**.  
It suggests Tamil songs based on lyrics, singers, and music directors.

---

## ✨ Features
- Content-based filtering using **TF-IDF** and **Cosine Similarity**
- Flexible **search** (partial or full song name)
- Recommendations with **song details**:
  - 🎵 Title
  - 🎤 Singers
  - ⭐ Rating
  - ▶️ URL
  - 🖼️ Movie image
- Handles missing values in the dataset gracefully

---

## 📂 Dataset
The recommender uses a preprocessed dataset:

- **tamil_songs_corpus_preprocessed_data.csv**
  - `song_title` → Title of the song
  - `music` → Music director
  - `song_lyrics` → Song lyrics
  - `song_singers` → Singer names
  - `song_rating` → Rating of the song
  - `song_url` → Link to lyrics/streaming site
  - `movie_image` → Poster or cover image

---

## ⚙️ Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/tamil-music-recommender.git
   cd tamil-music-recommender
