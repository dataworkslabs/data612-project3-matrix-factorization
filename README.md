# Matrix Factorization Methods

Comparing classic SVD and SGD-based SVD for collaborative filtering on the
MovieLens 1M dataset.

## Overview

This project builds a recommender system that predicts movie ratings using
matrix factorization. The user-item ratings matrix is compressed into a small
number of latent factors, then used to predict ratings for movies a user
hasn't seen.

Two methods are implemented and compared:

1. **Classic SVD** – requires a complete matrix, so missing ratings are
   handled with mean-centering and imputation before factoring.
2. **SVD via Stochastic Gradient Descent (SGD)** – learns the factors
   directly from observed ratings only, without inventing values for
   missing ones.

## Data

[MovieLens 1M](https://grouplens.org/datasets/movielens/1m/) – about 1
million ratings (1–5 stars) from ~6,000 users on ~4,000 movies. The dataset
is downloaded automatically when the notebook runs.

## Results

| Method      | Test RMSE |
|-------------|-----------|
| Classic SVD | 0.9723    |
| SGD-SVD     | 0.9888    |

Classic SVD performed slightly better on this run. The data was very sparse
(96.4% missing), so mean-centering by movie was a reasonably strong guess for
missing values.

