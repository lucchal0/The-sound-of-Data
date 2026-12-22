# The Sound of Data

## Authors
- Alessandro Lucchesi — Student ID: 61679A
- Manuele Stufano — Student ID: 51688A

## Objective

This project analyzes how music tracks can be grouped based on their audio features.

The research question is:

> **Is it possible to identify groups of musically similar tracks using audio features, without providing the music genre in advance?**

To answer this question, we analyze the audio features of individual tracks, group genres into families based on their profiles, and apply K-Means to individual tracks. We then compare the resulting clusters with the original labels available in the dataset.

The analysis measures similarities within the selected feature space. It does not directly measure listeners' judgments and, on its own, does not allow conclusions to be drawn about human cognitive or perceptual processes.

## Dataset

We used the [Spotify Tracks Dataset available on Kaggle](https://www.kaggle.com/datasets/saichaitanyareddyai/spotify-tracks-dataset-audio-features). The notebook downloads the dataset using `kagglehub` and loads the `spotify-tracks-dataset-detailed.csv` file.

After removing exact duplicates, the analyzed dataset contains 113,550 rows, 89,741 distinct tracks, and 114 genres. Some tracks are associated with multiple genres.

## Key Results

For genre clustering, we used median audio profiles and hierarchical clustering. We selected K=10 to explore a more detailed grouping, although both the silhouette score and the Davies-Bouldin index favor K=3.

For individual track clustering, we used nine standardized audio features. K=7 was selected for exploratory interpretation; K=2 achieved the highest silhouette score among the tested values (0.2628 compared to 0.1947 for K=7). This suggests that the clusters are not clearly separated.

For tracks associated with a single genre, K=7 achieved an AMI of 0.1865, compared to 0.0824 for K=2. The comparison with the original labels reveals partial similarities, rather than a complete correspondence between clusters and genres.

## Repository Structure

```text
.
├── README.md
├── The_Sound_of_Data_notebook.ipynb
├── data/
│   └── README.md
├── figures/
│   └── grafici/
│       └── README.md
└── presentation/
    └── README.md
```

- `The_Sound_of_Data_notebook.ipynb`: notebook containing data preparation, exploratory analysis, clustering, and interpretation of the results.
- `data/README.md`: detailed documentation of the dataset and analyses.
- `figures/grafici/`: directory intended for charts exported from the notebook.
- `presentation/`: directory intended for the final presentation.

The dataset is downloaded from Kaggle directly by the notebook and is not included in the repository.

## Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1UIBYzDmLtHwEHjKpNptIHOul7MxNuXfc).

## Limitations

The results depend on the nine selected audio features, the standardization process, and the choice of the number of clusters. K-Means uses Euclidean distances, and the silhouette scores indicate limited separation, particularly for K=7.

Genre labels can be multiple; therefore, some percentages describe track-genre associations rather than tracks belonging exclusively to a single category. The first two PCA components explain 47.99% of the variance and provide only a projection of the data. The dataset does not contain direct similarity ratings provided by listeners.
