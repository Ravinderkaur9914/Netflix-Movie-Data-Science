# Netflix-Movie-Data-Science
An end-to-end data science project applying the full data science workflow — data collection, cleaning, exploratory data analysis (EDA), feature engineering, and visualization — to a dataset of ~9,800 Netflix movies, in order to uncover patterns in genre popularity, audience ratings, and release trends that support data-driven business decisions.
# 📖 Problem Statement

Netflix relies heavily on data science, AI, and ML — from recommendation engines to understanding customer behavior and viewing patterns. This project takes on the role of a data scientist working with a raw dataset of 9,000+ movies, applying a structured data science workflow to clean, transform, analyze, and visualize the data in order to answer key business questions:

What is the most frequent genre of movies released on Netflix?
Which movies have the highest votes in the Vote_Average column?
What movie got the highest popularity, and what's its genre?
What movie got the lowest popularity, and what's its genre?
Which year had the most filmed/released movies?
# 🔬 Data Science Workflow

This project follows a standard data science pipeline:
<img width="1300" height="260" alt="image" src="https://github.com/user-attachments/assets/6df63717-1885-4cff-bce0-86cdf7fc8fc7" />
# Stage	                     What was done
1. Data Collection	: Loaded raw dataset (mymoviedb.csv) with 9,827 records and 9 features
2. Data Cleaning	: Parsed dates, handled data types, removed low-value/noisy columns, checked for nulls & duplicates
3. Feature Engineering: 	Extracted release year, binned Vote_Average into quartile-based categories, exploded multi-label Genre column
4. Exploratory Data Analysis : 	Statistical summaries, distribution analysis, outlier detection
5. Visualization: 	Count plots, bar charts, pie charts, and histograms using Matplotlib & Seaborn
6. Insights & Recommendations : 	Translated findings into business-relevant conclusions.
7. # 🗂️ Dataset
File: mymoviedb.csv
Size: 9,827 rows × 9 columns
Features: Release_Date, Title, Popularity, Vote_Count, Vote_Average, Original_Language, Genre, Overview, Poster_Url
Target of analysis: Genre trends, popularity, and audience rating patterns (not a supervised ML label — this is an unsupervised, insight-driven analysis)
Data Cleaning & Feature Engineering
Converted Release_Date to datetime and extracted the release year as a usable feature
Dropped low-value columns for analysis: Overview, Original_Language, Poster_Url
Cast Vote_Average to numeric and engineered a categorical feature via quartile binning: not_popular, below_avg, average, popular
Split and exploded the comma-separated Genre column so each row represents a single genre (multi-label → single-label transformation)
Checked for and removed missing values to ensure a clean, model-ready dataset
# 📊 Key Insights
Question	Insight
Most frequent genre	Drama
Popular vote category	25.5% of movies are classified as "popular"
Highest popularity movie	Spider-Man: No Way Home
Lowest popularity movies	The United States vs. Billie Holiday, Threads
Year with most releases	2020
# 📈 Visualizations

Charts built with Matplotlib & Seaborn as part of the EDA stage:
1. Genre Distribution
 <img width="513" height="516" alt="image" src="https://github.com/user-attachments/assets/b019b341-faab-4780-b3d2-27bb27829129" />
 
 Drama is the most frequent genre by a clear margin, followed by Comedy and Action.


2.  Vote Average Distribution
<img width="716" height="470" alt="image" src="https://github.com/user-attachments/assets/76dab220-ec26-4c5b-bf73-89e4f8bf93e3" />

Movies categorized by quartile-based rating bins: not_popular, below_avg, average, popular.


3. Highest vs. Lowest Popularity
 <img width="644" height="653" alt="image" src="https://github.com/user-attachments/assets/495dc0c0-18c4-48de-9260-d35dbec7babf" />

Comparing the most and least popular titles in the dataset.


4. Release Year Distribution
<img width="570" height="438" alt="image" src="https://github.com/user-attachments/assets/a6a67d94-c5f3-45aa-a78a-b69b05860d7a" />

2020 stands out as the year with the highest number of releases in the dataset.

# 🛠️ Tech Stack & Skills Demonstrated

Languages & Tools

Python 3, Jupyter Notebook

Libraries

pandas & numpy – data wrangling, cleaning, and numerical operations
matplotlib & seaborn – statistical data visualization

# Data Science Skills

Data cleaning & preprocessing
Feature engineering (binning, date extraction, multi-label explosion)
Exploratory data analysis (EDA)
Statistical summarization
Data storytelling & visualization
Translating analytical findings into business recommendations
# 🚀 Getting Started
Prerequisites
bash
pip install pandas numpy matplotlib seaborn jupyter
Running the notebook
Clone this repository
bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
Add the mymoviedb.csv dataset to the project root
Launch Jupyter and open the notebook
bash
   jupyter notebook Netfix_Movie.ipynb
Run all cells to reproduce the analysis and visualizations
# 📁 Project Structure
.
├── Netfix_Movie.ipynb                     # Main data science notebook
├── movie_data_analysis_project_ppt.pptx   # Project presentation
├── mymoviedb.csv                          # Dataset (not included — add locally)
├── images/                                # Images used in this README
│   ├── banner.png
│   ├── workflow.png
│   ├── genre_distribution.png
│   ├── vote_average_distribution.png
│   ├── popularity_comparison_pie.png
│   └── release_year_distribution.png
└── README.md
# 📌 Conclusion & Business Recommendations

This data science project shows that Drama dominates Netflix's movie catalog by genre frequency, roughly a quarter of movies fall into the "popular" vote category, and 2020 saw the highest volume of movie releases in the dataset. These insights can help Netflix prioritize content acquisition by genre, calibrate recommendation-model weighting toward high-performing genres, and inform release-scheduling strategy.

# 🔮 Future Scope
Build a content-based recommendation model using genre and rating features
Apply sentiment analysis on movie overviews (if reintroduced) to correlate tone with popularity
Use time-series analysis on release trends to forecast future content strategy
Cluster movies (e.g., K-Means) based on popularity and rating patterns to identify content segments
# 📄 License

This project is for educational purposes as part of a data science portfolio.
