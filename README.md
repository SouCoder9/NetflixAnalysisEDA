# Movie and TV Show Data Analysis

This project provides a comprehensive data analysis and cleaning workflow for a dataset containing nearly 10,000 movie and TV show titles. The analysis focuses on popularity trends, genre distribution, and viewer ratings.

## Dataset Summary

The source data, originally loaded from `netflix_titles.csv`, consists of several key attributes:

* **Initial Rows**: 9,827
* **Initial Columns**: 9
* **Key Features**: Release Date, Title, Popularity, Vote Count, Vote Average, and Genre
* **Data Quality**: The dataset contained 0 duplicates and 0 missing values upon initial inspection.

## Data Cleaning and Preprocessing

To facilitate accurate analysis, the following transformations were performed:

* **Date Standardization**: Converted `Release_Date` to datetime objects and extracted the year for temporal trend analysis.
* **Feature Engineering**:
* Categorized `Vote_Average` into four distinct bins (*not_popular*, *below_average*, *average*, and *popular*) based on statistical quartiles.
* Normalized genres by splitting comma-separated strings into individual rows, expanding the dataset to 25,552 entries for granular genre analysis.


* **Column Pruning**: Removed non-analytical columns such as `Overview`, `Original_Language`, and `Poster_Url`.

## Key Insights

* **Most Frequent Genre**: Thriller was identified as the top genre by frequency.
* **Rating Distribution**: The average movie rating (Vote Average) is approximately 6.44.
* **Popularity Skew**: Media popularity is highly skewed toward a few blockbuster titles like *Spider-Man: No Way Home* and *The Batman*.
* **Production Trends**: A histogram of release years shows a significant increase in content production leading into the 2020s.

## Technical Stack

* **Language**: Python
* **Libraries**:
* `pandas` and `numpy` for data manipulation
* `matplotlib` and `seaborn` for data visualization


* **Environment**: Jupyter Notebook