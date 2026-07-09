# 🎬 Netflix EDA — Exploratory Data Analysis

An end-to-end exploratory data analysis (EDA) of the Netflix titles dataset, covering data cleaning, univariate and cross-dimensional analysis, outlier detection, feature engineering, and business insights.

## 📌 Project Overview

This project analyzes a catalog of **7,787 Netflix titles** to understand how content is distributed across type, country, release year, maturity rating, genre, and duration. The goal is to uncover patterns in Netflix's content strategy and translate them into actionable business recommendations.

## 📂 Dataset

| Field | Description |
|---|---|
| `show_id` | Unique identifier for each title |
| `type` | Movie or TV Show |
| `title` | Name of the title |
| `director` | Director(s) |
| `cast` | Cast members |
| `country` | Country/countries of production |
| `date_added` | Date added to Netflix |
| `release_year` | Year of original release |
| `rating` | Maturity rating (TV-MA, PG-13, etc.) |
| `duration` | Runtime in minutes (movies) or seasons (TV shows) |
| `genres` | Genre category/categories |
| `description` | Short synopsis |

**Source file:** `NetFlix.csv`

## 🧹 Data Cleaning

- Standardized column names (lowercase, underscores)
- Removed duplicate rows
- Trimmed whitespace from text columns
- Filled missing categorical values with `"Unknown"`
- Parsed `date_added` into proper datetime, derived `year_added` and `month_added`
- Converted `duration` into numeric `duration_value` with a derived `duration_unit`

## 📊 Analysis Performed

1. **Content Type Analysis** — Movie vs. TV Show split
2. **Top 10 Content-Producing Countries**
3. **Titles Released Each Year** — production trend over time
4. **Maturity Rating Analysis** — audience composition
5. **Genre Analysis** — most common content categories
6. **Movie Duration Analysis** — runtime distribution
7. **Outlier Detection** — IQR and Z-score methods on movie duration
8. **Feature Engineering** — release decade, content age, duration category
9. **Feature Analysis** — decade trends, content age distribution
10. **Cross Analysis** — country, year, and rating vs. content type

## 💡 Key Insights

- Netflix's catalog is **movie-heavy** (5,377 movies vs. 2,410 TV shows).
- The **United States, India, and the United Kingdom** are the top content-producing countries.
- Content production **peaked in the 2010s**, reflecting rapid catalog expansion.
- **TV-MA and TV-14** dominate maturity ratings, indicating a teen-and-adult-skewed audience.
- **International Movies** and **Dramas** are the most frequent genres.

## 🎯 Strategic Recommendations

1. Expand regional production partnerships beyond the U.S. and India.
2. Invest in more TV show production to balance the movie-heavy catalog.
3. Continue adding family-friendly, lower-maturity titles to broaden audience reach.

## 🛠️ Tech Stack

- **Python 3**
- **pandas** / **numpy** — data manipulation
- **matplotlib** / **seaborn** — visualization
- **Jupyter Notebook**

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/netflix-eda.git
cd netflix-eda

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook Netflix.ipynb
```

## 📁 Project Structure

```
netflix-eda/
├── NetFlix.csv          # Raw dataset
├── Netflix.ipynb        # Full EDA notebook
└── README.md            # Project documentation
```

## 👤 Author

**Akhil Bedi**

## 📄 License

This project is open source and available for educational and portfolio use.