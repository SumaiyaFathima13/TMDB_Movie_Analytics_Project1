# TMDB Global Movie Industry – Exploratory Data Analysis (EDA)

## 1. Project Overview

The TMDB Global Movie Industry Analysis project focuses on exploring and analysing movie data to understand trends and patterns in the global film industry.

The project uses Python, Pandas, NumPy, Matplotlib and Seaborn to perform data cleaning, data analysis and visualization.

The main objective is to gain insights into movie production, genres, popularity, ratings, revenue, budget and actor performance.

## 2. Project Objectives

1. Analyse movie production trends over the years.

2. Identify the most popular movie genres.

3. Compare movie budgets and revenues.

4. Calculate movie profit and Return on Investment (ROI).

5. Analyse movie ratings and popularity.

6. Identify the top 10 most prolific actors.

7. Find duplicate movie titles and possible remakes.

8. Identify unusual relationships between popularity and vote count.

9. Understand relationships between numerical variables using correlation analysis.

## 3. Dataset Description

The project uses six datasets:

Dataset              Description

Movies         -      Contains movie details such as title, release date, budget, revenue, runtime, popularity and ratings.

Genres         -      Contains genre IDs and genre names.

Movie Genres   -      Maps movies to their respective genres.

Cast           -      Contains actor names and character details for movies.

Crew           -      Contains crew members and their roles.

Movie Keywords -      Contains keywords associated with each movie.

Table Relationships

1. movies.movie_id connects with movie_genres.movie_id.

2. genres.genre_id connects with movie_genres.genre_id.

3. movies.movie_id connects with cast.movie_id.

4. movies.movie_id connects with crew.movie_id.

5. movies.movie_id connects with movie_keywords.movie_id.

## 4. Technologies Used

1. Python – Programming language.

2. Pandas – Data manipulation and analysis.

3. NumPy – Numerical operations.

4. Matplotlib – Data visualization.

5. Seaborn – Statistical visualization.

6. Jupyter Notebook – Development environment.

## 5. Data Cleaning and Preprocessing

The following data-cleaning activities were performed:

1. Loaded all six datasets.

2. Inspected dataset structure, shape and data types.

3. Checked missing and null values.

4. Standardized column names.

5. Identified and removed duplicate records where appropriate.

6. Converted release dates into datetime format.

7. Checked primary keys and duplicate records.

8. Checked relationships between tables and orphan records.

9. Handled missing values.

10. Identified zero and missing budget and revenue values.

## 6. Exploratory Data Analysis (EDA)

The following analyses were performed:

1. Distribution of movie budgets.

2. Distribution of movie runtimes.

3. Distribution of movie ratings.

4. Number of movies released per year.

5. Count of movies per genre.

6. Budget versus revenue analysis.

7. Popularity versus vote count analysis.

8. Average movie rating by genre.

9. Correlation heatmap of numerical variables.

10. Runtime outlier detection using the IQR method.

## 7. Business Questions and Analysis

The project addresses the following questions:

1. Which movies have the highest revenue?

2. Which movies have the highest budget?

3. Which movies generate the highest profit and ROI?

4. Which genres have the highest number of movies?

5. Which year had the highest movie production?

6. Which movies have unusual runtime values?

7. What is the primary genre of each movie, and how does average popularity differ across genres?

8. Who are the top 10 most prolific actors, and what is their average movie rating?

9. Which movie titles appear more than once, and what are their release years?

10. Which movies have unusual relationships between popularity and vote count?

## 8. Key Insights

The analysis aims to identify:

1. Movie production trends across different years.

2. Popular and frequently produced movie genres.

3. Relationships between movie budgets and revenues.

4. Movies with high profitability and ROI.

5. Actors with the highest number of movie appearances.

6. Differences in average ratings and popularity across genres.

7. Duplicate titles and potential movie remakes.

8. Unusual observations in movie popularity and vote counts.

## 9. Project Structure

TMDB-Movie-Industry-Analysis/
│
├── Dataset/
│   ├── movies.csv
│   ├── genres.csv
│   ├── movie_genres.csv
│   ├── cast.csv
│   ├── crew.csv
│   └── movie_keywords.csv
│
├── Notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_sql_analysis.ipynb
│   └── 03_pandas_analysis.ipynb
│   └── 04_visualizations.ipynb
│   └── app.py
│
└── README.md



## 10. How to Run the Project

1. Clone or download the project repository.

2. Install the required Python libraries.

3. Open Jupyter Notebook.

4. Load the datasets into the notebook.

5. Run the data-cleaning notebook.

6. Run the EDA notebook to explore the analysis and visualizations.

### Install Required Libraries

pip install pandas numpy matplotlib seaborn jupyter

## 11. Conclusion

This project demonstrates how exploratory data analysis can be used to understand the global movie industry.

By cleaning, analysing and visualizing movie datasets, we can identify patterns in movie production, genre distribution, popularity, ratings, budgets and revenues.

The project also provides practical experience in Python, Pandas, data preprocessing, data analysis and visualization.

**Project**: TMDB Global Movie Industry Analysis
**Domain**: Data Analytics
**Tools**: Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook
