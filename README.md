# 🎬 Movie Recommendation System

## Project Overview

This project is a **Movie Recommendation System** developed using
**Python** and **Machine Learning**. It recommends the **Top 5 similar
movies** based on the selected movie using **Content-Based Filtering**
and **Cosine Similarity**.

## Features

-   Recommend Top 5 Similar Movies
-   Content-Based Recommendation
-   Fast and Accurate Results
-   Built with Python

## Technologies Used

-   Python
-   Pandas
-   NumPy
-   Scikit-learn
-   Streamlit
-   Jupyter Notebook

## Dataset

-   movies.csv
-   main_data.csv

## Python Libraries

-   pandas
-   numpy
-   scikit-learn
-   streamlit

## Project Structure

``` text
Movie_Recommendation_System/
│── Movie Recommendation System.ipynb
│── app.py
│── movies.csv
│── main_data.csv
│── movies.pkl
│── similarity.pkl
│── requirements.txt
│── README.md
```

## Installation

``` bash
pip install -r requirements.txt
```

## Run the Project

``` bash
streamlit run app.py
```

## Working Process

1.  Load the dataset.
2.  Clean and preprocess the data.
3.  Create tags by combining movie features.
4.  Convert text into vectors using CountVectorizer.
5.  Calculate similarity using Cosine Similarity.
6.  Recommend the Top 5 similar movies.

## Sample Output

**Input:** Avatar

**Recommended Movies:** - Aliens - Guardians of the Galaxy - Moonraker -
Capricorn One - Lifeforce

## Future Improvements

-   Movie Posters
-   IMDb Ratings
-   Genre Filter
-   Search Functionality

## Author

**Sanika Malku Madarkhandi**

Data Analytics Intern
