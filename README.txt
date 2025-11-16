# Movie Data Analysis

## Overview
Analysis of movie dataset examining genres, popularity, ratings, and release trends.

## Data Processing
- **Data Loading**: Imported movie data from CSV with 9,827 entries
- **Data Cleaning**: 
  - Converted dates to year format
  - Removed unnecessary columns (overview, poster URLs, language)
  - Handled null values and duplicates
- **Feature Engineering**:
  - Categorized vote averages into: not_popular, below_avg, avg, above_avg
  - Split and exploded genre data for individual analysis

## Key Visualizations
- **Genre Distribution**: Bar chart showing most common movie genres
- **Vote Analysis**: Distribution of movie ratings across four categories
- **Popularity Analysis**: Identified most/least popular movies
- **Number of Movie Released Analysis**: Identified the number of movie released each 10 years

## Key Findings
- Dataset spans 19 unique genres with Drama being most frequent
- Vote ratings evenly distributed across categories
- "Spider-Man: No Way Home" (2021) - most popular movie
- Multiple movies share minimum popularity score

## Technologies
- Python, Pandas, NumPy
- Matplotlib, Seaborn for visualization
- Jupyter Notebook