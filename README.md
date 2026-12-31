
# Netflix Content Analytics and Insights
## 📌 Project Overview

This project presents an exploratory data analysis (EDA) of Netflix's movies and TV shows catalogue using Python. The analysis examines content distribution, geographical production patterns, genre popularity, release trends, duration, and audience ratings to uncover meaningful insights into Netflix's content library.

The project is built using the Netflix Movies and TV Shows dataset, containing 8,807 titles, and demonstrates practical data manipulation, cleaning, filtering, and analytical techniques.

## 🎯 Project Objectives

- Analyze the distribution of Movies and TV Shows on Netflix.
- Identify Netflix titles associated with Bangladesh.
- Explore content released after 2020 and the newest releases.
- Investigate country-wise content production and India's global position.
- Identify the most prevalent genres in the catalogue.
- Examine yearly trends in Netflix content additions.
- Analyze movie durations and the number of seasons in TV shows.
- Explore content ratings to understand audience classification.

## 🛠️ Technologies & Tools

- **Python** — Core programming language
- **Pandas** — Data manipulation, cleaning, filtering, and analysis
- **NumPy** — Numerical operations and statistical calculations
- **Jupyter Notebook** — Interactive data analysis environment

## 📂 Dataset

**Dataset:** Netflix Movies and TV Shows

**Source:** [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)

- Total records: 8,807 titles
- Data format: CSV
- Primary file: `netflix_titles.csv`

The dataset contains information such as title, content type, director, cast, country, release year, date added, rating, duration, and genre classification.

## 🔍 Analysis & Methodology

### 1. Data Exploration
- Inspected dataset structure, dimensions, and data types.
- Examined descriptive statistics.
- Identified missing values across relevant columns.

### 2. Data Cleaning & Preprocessing
- Replaced missing values in director, cast, and country columns with `"Unknown"`.
- Removed records with missing date-added, rating, or duration values.
- Split duration into numerical values and units.
- Converted date-added values into datetime format.
- Extracted the year content was added to Netflix.

### 3. Exploratory Data Analysis
- Content type distribution analysis.
- Bangladesh-related content filtering.
- Release-year and recent-title analysis.
- Country-wise content distribution.
- Genre frequency analysis.
- Yearly content addition trends.
- Movie duration and TV show season analysis.
- Content rating distribution analysis.

## 📊 Key Findings

- **Content Distribution:** Movies account for approximately 70% of the catalogue, with 6,126 movies and 2,664 TV shows.
- **Country-wise Analysis:** The United States leads in content production, followed by India, with 1,008 titles.
- **Genre Insights:** International Movies, Dramas, and Comedies are among the most prominent categories.
- **Content Addition Trends:** 2019 recorded the highest number of content additions, with 2,016 titles.
- **Movie Duration:** The average movie duration is approximately 100 minutes.
- **Longest Movie:** *Black Mirror: Bandersnatch* has a duration of 312 minutes in the analyzed dataset.
- **TV Show Seasons:** *Grey's Anatomy* has the highest number of seasons, with 17.
- **Audience Ratings:** TV-MA is the most common content rating in the catalogue.
- **Bangladesh-related Content:** The analysis identified four Bangladeshi films in the dataset.

## 💡 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Data Manipulation with Pandas
- Numerical Analysis with NumPy
- Missing Value Handling
- Data Filtering and Sorting
- Grouping and Frequency Analysis
- DateTime Processing
- Insight Extraction and Analytical Reporting

## 📁 Project Structure

```text
Netflix-Content-Analytics/
│
├── Netflix_Content_Analysis_project
├── netflix_titles.csv
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Ensure Python is installed on your system.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Imtiazpias/Netflix-Content-Analytics.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Netflix-Content-Analytics
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy jupyter
   ```

4. Ensure the dataset `netflix_titles.csv` is available in the project directory.

5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `Netflix_Content_Analysis_project.ipynb` and run the cells sequentially.

## 📌 Future Improvements

- Develop interactive visualizations using Matplotlib, Seaborn, or Plotly.
- Build an interactive dashboard using Power BI or Streamlit.
- Perform deeper trend analysis on Netflix content.
- Explore additional insights through advanced statistical analysis.

## 👨‍💻 Author

**MD Imtiaz Hossen**

Computer Science and Engineering  
Daffodil International University

---
