# Netflix Data Cleaning and Visualization

## Project Overview

This project focuses on cleaning, preprocessing, analyzing, and visualizing a Netflix titles dataset using Python.

The main objective is to demonstrate practical data cleaning techniques and exploratory data analysis using Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset

The dataset contains information about Netflix movies and TV shows, including:

- Show ID
- Content Type
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

The original dataset contains 8,807 records and 12 columns.

## Data Cleaning

The following data-cleaning steps were performed:

1. Loaded the Netflix dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Identified missing values.
4. Handled missing categorical values by replacing them with `Unknown`.
5. Checked for duplicate records.
6. Removed duplicate records if present.
7. Standardized column names.
8. Converted the `date_added` column into datetime format.
9. Extracted movie duration values for analysis.
10. Identified potential outliers using the IQR method.

Potential outliers were reviewed rather than automatically removed because unusual movie durations may represent legitimate observations.

## Visualizations

The project contains the following visualizations:

### 1. Movies vs TV Shows

![Content Type](visualizations/content_type.png)

### 2. Top 10 Countries Producing Netflix Content

![Top Countries](visualizations/top_countries.png)

### 3. Netflix Content by Release Year

![Release Year](visualizations/release_year.png)

### 4. Netflix Content Ratings

![Ratings](visualizations/ratings.png)

### 5. Movie Duration Distribution

![Movie Duration](visualizations/duration.png)

## Key Findings

The analysis explores:

- The distribution of Movies and TV Shows on Netflix.
- Countries contributing the most Netflix content.
- Trends in Netflix content across release years.
- The most common content ratings.
- The distribution of movie durations.
- Potential outliers in movie duration.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Data-Cleaning-Visualization/
│
├── data/
│   ├── netflix_titles.csv
│   └── netflix_cleaned.csv
│
├── notebooks/
│   └── netflix_analysis.ipynb
│
├── visualizations/
│   ├── content_type.png
│   ├── top_countries.png
│   ├── release_year.png
│   ├── ratings.png
│   └── duration.png
│
├── .gitignore
├── README.md
└── requirements.txt