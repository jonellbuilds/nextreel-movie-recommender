# NextReel: movie recommendation system

A content-based recommender in one HTML file. No build step, server or API key.

## How it works
Each movie is a vector of genre tags and director, weighted by TF-IDF.
Cosine similarity compares unwatched movies with the ones you liked.
The score is half the average similarity and half the closest match.

## Add movies
Add a line to `RAW` in `index.html`: `title|year|director|tag1 tag2`
