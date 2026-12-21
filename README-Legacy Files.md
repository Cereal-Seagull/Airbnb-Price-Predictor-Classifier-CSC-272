# Airbnb-Price-Predictor-Classifier-CSC-272

An exploratory machine-learning project that classifies Airbnb listings into relative price bands using listing and location data. This repository preserves the original course project and is intended to be revamped into a reproducible, tested, and clearly evaluated application.

## Project status

The current implementation is sourced from a series of Google Colab notebook, the main one of interest being found in [`Airbnb's predictor file_CSC-272.ipynb`](./Airbnb's%20predictor%20file_CSC-272.ipynb). It is old code from my early college career with plenty of implementation issues.

The original project contained as of the initiation of this GitHub project:

- A single .ipynb that 
    -  Combines data from "December 2023 Inside Airbnb" listing data for 5 cities: Chicago, the District of Columbia, Los Angeles, New York City, and San Francisco.
    - Selects as potential variables for analysis: 
        - listing
        - room
        - neighborhood
        - geographic features
        - /# bedrooms and bathrooms
    - Assigns each listing one of four **city-relative** bins: `Lowest`, `Lower`, `Higher`, or `Highest`, using that city's average nightly price as the reference.
    - Experiments with multiple manually implemented classifiers, including 
        - Euclidean Distance K-nearest neighbor
        - Cosine Similarity K-nearest-neighbor
        - Custom Naive Bayes-style 
        - Majority-class and random baselines.
    - Calculates accuracy and per-class precision, recall, and F1 scores in notebook cells.

The current state of the project predicts a price **category** rather than a numeric nightly price. Its goal was purely explorative. The original files relied on Google Colab/Drive, which are to be replaced with appropriate files located within the GitHub repo. Code is run per-city, as attempts to run any larger frequently causes memory issues and crashes. 


Current known errors:
    - References data frames that are not loaded in the notebook
    - Contains deliberate `assert False` stops
    - KNN experiment includes target-category encodings in its distance features, which must be removed before its scores can be trusted.

## Data

The original notebook's data was retrieved from [Inside Airbnb's Get the Data page](https://insideairbnb.com/get-the-data/). This data was retrieved on October 21st, 2024. It was then cleaned and altered to fit project needs. As per the needs of this renovation, only the cleaned data will be posted in this repository. If you want to use the original data yourself, please go to [Inside Airbnb's Get the Data page](https://insideairbnb.com/get-the-data/)

The historical data is not included in this repository. Before running or comparing experiments, obtain the appropriate source files and record their source, retrieval date, and license/usage terms. Do not commit raw listing data unless its terms and repository policy explicitly permit it. The revamp should document the required filenames/schema and provide a local data setup path.

## Getting started

There is currently no  supported local setup or one-command run procedure. In order to explore the original work, you would have to:

1. Open the notebook in Google Colab or a local Jupyter environment.
2. Obtain the historical Inside Airbnb listing files for the five cities from either a Google Drive or local file.
3. Load each dataset into the variable names expected by the notebook before running the data preparation cells.
4. Review the notebook's execution stops and large pairwise-distance sections before running cells from top to bottom.

These steps describe the legacy notebook, not a validated workflow. See [`ROADMAP.md`](./ROADMAP.md) for the planned move to documented data inputs, repeatable preprocessing, leakage-safe evaluation, and automated tests.

## Legacy repo layout

```text
.
├── README.md
├── ROADMAP.md
└── Airbnb's predictor file_CSC-272.ipynb
```

## Scope and limitations

This project is purely for experimentation. All relative categories depend on the cleaned dataset and city-specific price distribution; they are not a guarantee of actual market value nor a recommendation for setting a price for any given listing. Listing prices and availability change over time, and the existing data is as-now historical.
