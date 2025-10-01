# 🎬 IMDb Top 1000 Movies – Exploratory Data Analysis (EDA)

This project explores the **IMDb Top 1000 Movies dataset**, performing data cleaning, visualization, and feature engineering.  
The goal is to extract insights about **movie ratings, genres, directors, actors, and trends over time**.

---

## 📂 Dataset Overview
- **Rows**: 1000 movies  
- **Columns**: 16 (Title, Year, Rating, Genre, Director, Actors, Gross, Votes, etc.)  
- **Target Features**: `IMDB_Rating`, `Meta_score`, `Gross`  

---

## ⚙️ Instructions to Run

### 1️⃣ Clone Repository
```bash
git https://github.com/Gokul-bit165/-IMDb-Top-1000-Movies-Exploratory-Data-Analysis-EDA-.git
cd IMDb-Top-1000-Movies-Exploratory-Data-Analysis-EDA
```

### 2️⃣ Create Virtual Environment
```bash
conda create -n imdb python=3.10 -y
conda activate imdb
```

### 3️⃣ Install Requirements
```bash
pip install -r requirements.txt
```

### 4️⃣ Run Jupyter Notebook
```bash
jupyter notebook
```
Open `imbd-analysis.ipynb` to explore analysis step by step.

---

## 🔹 Data Cleaning
- Converted `Released_Year` → numeric.  
- Converted `Runtime` → minutes (float).  
- Cleaned `Gross` → numeric (removed commas).  
- Handled missing values in `Certificate`, `Meta_score`, and `Gross`.  

---

## 🔹E D Analysis

### Distribution of IMDb Ratings
Most movies are rated between **7.5 and 9.0**, with very few above 9.0.  

![IMDB Rating Distribution](images/distribution_imdb.png)

### Top 10 Genres
**Drama** dominates, followed by **Comedy** and **Action**.  

![Top Genres](images/top_10_commongenre.png)

### Runtime Distribution
Most movies run **90–150 mins**. Very long movies (>200 mins) are rare.  

![Runtime Distribution](images/runtime.png)

### Released Year Distribution
Most top-rated movies are from **1990–2010s**.  

![Year Distribution](images/released_years.png)

---

## 🔹 Relationship Analysis

### IMDB Rating vs Gross
Higher-rated movies don’t always mean higher box office collections.  

![Rating vs Gross](images/rating_gross.png)

### Ratings Over Time
Average IMDb ratings fluctuate, with peaks around **1970s–1990s classics**.  

![Rating Over Years](images/avgimdb_rating.png)

---

## 🔹 Insights

### Top Directors (by IMDb Rating)
Directors like **Christopher Nolan, Francis Ford Coppola, and Frank Darabont** dominate the top-rated movies list.  

![Top Directors](images/top10_directors.png)


### Highest Grossing Movies
Blockbusters like *Avengers: Endgame* and *Titanic* dominate the box office.  

### Top Movies by IMDb Rating
*The Shawshank Redemption (9.3)* and *The Godfather (9.2)* top the list.  

![Top Movies](images/top10_movies.png)

---

## 🔹Feature Engineering

New features created for deeper analysis and ML models:

- `Runtime_Category` → Short, Medium, Long.  
- `Decade` → Decade of release (1970s, 1980s, etc.).  
- `Movie_Age` → Age of the movie (2025 – Year).  
- `Main_Genre` → Extracted first genre.   
- `Gross_Category` → Low / Medium / High earners.  
- `Rating_Gap` → Difference between Audience (IMDb) and Critics (Meta Score).  

These features can be used for:  
- Predicting movie popularity.  
- Understanding genre trends over decades.  
- Comparing critics vs audience preferences.  

---

## 📌 Conclusion
- **Drama** is the most dominant genre.  
- **1990–2010s** produced the most top-rated films.  
- **High IMDb ratings do not always guarantee high box office gross.**  
- **Feature engineering** allows deeper insights (runtime impact, decade trends, critic vs audience gap).  

---

✨ Next steps: Build ML models to predict **IMDb rating or gross revenue** using engineered features.
