# IMDB_Analysis
📌 Project Overview

This project analyzes movie-related data such as ratings, budgets, genres, directors, and audience engagement metrics.
The goal is to clean the dataset, engineer new features, perform EDA, and derive insights to understand what influences movie performance on IMDb.

🧹 1. Data Cleaning & Preprocessing

Key steps performed:

✔ Removed unnecessary columns
✔ Fixed incorrect column names
✔ Dropped rows with missing values in gross and budget
✔ Filled missing values in language with "English"
✔ Removed duplicate records
✔ Converted pipe-separated genre string into list
✔ Extracted:

genre_1 → primary genre

genre_2 → secondary genre

Techniques used:
drop(), isnull(), fillna(), apply(), lambda functions, filtering with ~np.isnan().

🛠 2. Feature Engineering
Top IMDb 250 Movies List
Sorted by IMDb score and filtered using number of votes

Director-Level Score Table
Using pivot_table() to compute average IMDb score

Genre-level profitability analysis
Grouped dataset by genres to compare mean gross income

📊 3. Exploratory Data Analysis (EDA)

Insights generated:
📌 Genre trends → most frequent and highest earning genres
📌 Director performance → top-rated directors
📌 Correlation analysis between:

budget & gross
num_voted_users & IMDb score
📌 Outlier detection
📌 Rating distributions

Tools: Matplotlib, Pandas, NumPy

📈 4. Visualizations

Top 10 directors by average IMDb score
Genre-wise gross revenue
Budget vs IMDb score scatter plot
Distribution plots for ratings and number of votes
These helped understand patterns clearly and present insights visually.

📝 5. Key Insights

✨ Action, Adventure & Drama are the most popular genres
✨ Higher number of votes strongly correlates with better IMDb score
✨ A few directors consistently produce highly rated movies
✨ Strong evidence of data skew in budget & gross values

🎯 Outcome

This project shows your ability to:
Work with messy real-world datasets
Clean and preprocess large movie metadata
Perform analysis using pure Python
Communicate insights with visualizations
Create reusable data workflows

🧠 What I Learned

Handling missing and inconsistent data
Splitting multi-category columns (genres)
Using pivot tables in Pandas
Applying lambda functions for transformation
Filtering & slicing DataFrames
Building ranking systems (IMDb Top 250)
EDA best practices

📂 Technologies Used

Python: Pandas, NumPy, Matplotlib
Jupyter Notebook
CSV Data Processing
