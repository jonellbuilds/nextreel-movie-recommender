# NextReel: movie recommendation system

A content-based recommender in one HTML file. No build step, server or API key.

## How it works
Each movie is a vector of genre tags and director, weighted by TF-IDF.
Cosine similarity compares unwatched movies with the ones you liked.
The score is half the average similarity and half the closest match.

## Deploy on GitHub Pages
1. Create a new public repository.
2. Upload `index.html` and `README.md` to the root (Add file > Upload files) and commit.
3. Go to Settings > Pages, choose "Deploy from a branch", select `main` and `/ (root)`, then Save.
4. After a minute or two the site is at `https://<username>.github.io/<repo>/`.

## Add movies
Add a line to `RAW` in `index.html`: `title|year|director|tag1 tag2`
