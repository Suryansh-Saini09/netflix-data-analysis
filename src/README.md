# Netflix Data Analysis Project

## Project Overview

This is a beginner-friendly exploratory data analysis project using the Netflix titles dataset. The goal of this project is to understand the dataset, analyze Netflix content trends, create visualizations, identify data quality issues, and save a cleaned version of the dataset.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset contains information about Netflix Movies and TV Shows, including:

- Title
- Type
- Director
- Cast
- Country
- Date added
- Release year
- Rating
- Duration
- Genre/category
- Description

The original dataset was placed in:

```text
data/raw/
```

The cleaned dataset was saved in:

```text
data/processed/
```

## Analysis Performed

This project includes:

- Dataset overview
- Missing value analysis
- Movies vs TV Shows comparison
- Top countries by number of Netflix titles
- Content rating distribution
- Release year trends
- Movies vs TV Shows over time
- Top Netflix genres/categories
- Basic data cleaning

## Key Insights

- Netflix has more Movies than TV Shows in this dataset.
- The most common ratings are TV-MA and TV-14.
- The dataset contains more recent content, especially from the 2010s onward.
- Common categories include international content, dramas, and comedies.
- Some columns had missing values, especially director, cast, country, and date_added.
- Some incorrect values appeared in the rating column, such as movie durations.

## Data Cleaning

The following cleaning steps were performed:

- Filled missing values in selected columns with `Unknown`.
- Removed incorrect rating values that contained movie durations such as `74 min`, `84 min`, and `66 min`.
- Saved the cleaned dataset as:

```text
data/processed/netflix_titles_cleaned.csv
```

## Project Structure

```text
first-ml-project/
  data/
    raw/
    processed/
  notebooks/
  src/
  README.md
  requirements.txt
```

## How to Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook inside the `notebooks/` folder and run the cells from top to bottom.
