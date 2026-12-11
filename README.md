# Business & Content Strategy Analysis: Netflix Catalog (~8,800 Titles)

**Tools:** R (`tidyverse`, `lubridate`, `stringr`, `ggplot2`) | **Methods:** Data Cleaning, Trend & Genre EDA, Multiple Linear Regression

## 📌 Business Objective
Evaluated how Netflix’s catalog growth, format mix (Movies vs. TV Shows), genre concentration, and content duration evolved over time using ~8,800 titles from the [Netflix Movies and TV Shows Dataset (Kaggle)](https://www.kaggle.com/datasets/rahulvyasm/netflix-movies-and-tv-shows). Built to inform content acquisition, catalog positioning, and media strategy decisions.

---

## 🔧 Data Engineering & Modeling Workflow
1. **String & Date Parsing:** Converted `date_added` strings into proper dates using `lubridate::mdy()`, extracted release years, and parsed numeric durations from text strings (`duration_num`) via regex (`str_extract()`).
2. **Multi-Label Genre Unnesting:** Split comma-separated genre tags (`separate_rows()`) to rank top categories across the catalog and extracted primary genres (`main_genre`) for regression modeling.
3. **Exploratory & Regression Analysis:** Tracked annual catalog additions, compared Movies vs. TV Shows, and fitted multiple linear regression models (`lm()`) evaluating format, release year, and genre effects on duration (achieving up to **$R^2 = 0.851$** in the genre-augmented specification).

---

## 📊 Key Findings & Strategic Takeaways
* **Post-2015 Expansion Wave:** Catalog additions accelerated sharply after 2015, aligning with Netflix’s pivot toward aggressive original programming and global scaling.
* **Catalog Mix & Global Reach:** Movies outnumber TV shows overall, while high-volume categories like international titles, dramas, and comedies reflect a strategy balancing broad mass appeal with cross-market expansion.
* **Format & Duration Dynamics:** Content type and release year significantly predict duration ($R^2 = 0.792$ for format + release year; $R^2 = 0.851$ when incorporating genre), with subtle downward duration shifts in newer releases and structural differences between feature runtimes and episodic counts.
* **Analytical Caveats:** Catalog listings capture availability rather than viewership hours or retention, and relying purely on historical catalog trends risks reinforcing existing bias if not paired with audience and diversity metrics.

---

## 📈 Featured Visualizations

### Top 10 Genres Across Catalog
![Top 10 Genres Across Netflix Catalog](netflix_top_genres.png)

### Duration Trends by Content Type & Release Year
![Content Duration Trends by Format & Release Year](netflix_duration_trends.png)

---

## 🚀 How to Reproduce
1. Download or clone the repository and open the `.Rmd`/`.R` script in RStudio.
2. Install required packages:
   ```r
   install.packages(c("tidyverse", "lubridate"))
3. Point read.csv() to netflix_titles.csv and run the code chunks.
