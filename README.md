# Grouping 174,000 Spotify tracks by sound

A notebook that explores songs released since 1920 and groups them by how they sound, as a first step towards content-based recommendations.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/redwaneaitouammi/Data_Science_Recommendation_System_Sotify_Dataset/blob/main/Project6_Data_Science_Recommendation_System_Sotify_Dataset.ipynb)

## What is inside

1. **Exploration:** distributions, correlations, most frequent and most popular artists, and how songs have changed over time.
2. **Preparation:** scaling the audio features, such as energy, tempo and acousticness.
3. **Dimension reduction:** a principal component analysis. The first two components keep about 42% of the variance.
4. **Clustering:** k-means into 6 groups, with the number of groups studied using the elbow method and silhouette scores.

## Limits

The silhouette score is low, at about 0.15 for 6 groups on a scale that goes up to 1, so the groups overlap. The notebook stops at clustering: it does not yet recommend tracks.

## Data

The Spotify dataset (1921 to 2020) from Kaggle. It is not included here, so download `data.csv` and change its path in the notebook before running it.
