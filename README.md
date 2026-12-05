# Adaptive Movie Recommendation UI

This project extends a MovieLens movie recommender with an interactive interface that changes based on user feedback.

## Run it
1. Open Google Colab.
2. Upload `Adaptive_Movie_Recommendation_UI.ipynb`.
3. Run all cells from top to bottom.
4. The notebook downloads the public MovieLens Small dataset automatically.
5. Choose a genre, request recommendations, and use Helpful / Not helpful to see the interface adapt.

## Adaptive behavior
- The user chooses a genre and list size.
- Positive feedback increases the displayed list size and increases the weights of the selected movie's genres.
- Negative feedback reduces the displayed list size and lowers the weights of the selected movie's genres.
- The next recommendation list is recalculated using these weights.

## Data source
MovieLens Small dataset: https://files.grouplens.org/datasets/movielens/ml-latest-small.zip

## Important
This is a small educational prototype. It uses a simple feedback-based ranking method and is not a production recommendation service.
