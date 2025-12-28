Social Media Usage Data Analysis Project
Clean and analyze synthetic social media usage data using Python, focusing on data generation, cleaning, visualization, and insights for categories like Food, Fashion, Health, and more.
​

Project Overview
This repository demonstrates a complete data science workflow for social media analytics:

Generate 1200 realistic posts with metrics (likes, retweets, comments)

Clean outliers and missing values (1082 rows after cleaning)

Visualize distributions via histograms and boxplots

Analyze engagement by category using pandas, seaborn, and matplotlib

​

Built as a BCA Data Science portfolio project following IBM coursework standards.

​

Files
File	Description
socialmediausage.ipynb	Jupyter notebook with full analysis pipeline 
s
​
task-by-task-guide-Social-Media-Project.pdf	Step-by-step project guide and requirements 

​
socialmediadata.csv	Generated dataset (created during notebook execution) 

​


Key Features
Data Generation: Realistic social media posts using lognormal distributions for engagement metrics

Data Cleaning: Remove top 2% outliers, handle nulls/duplicates, and datetime conversion

Visualizations:

Likes histogram showing skewed distribution

Category-wise boxplot for engagement comparison
ppl-ai-file-upload.s3.amazonaws
​

Analysis: Mean likes by category, statistical summaries

Tech Stack

text
Python 3.x
pandas, numpy
matplotlib, seaborn
Jupyter Notebook
Setup & Run

Install dependencies: pip install pandas numpy matplotlib seaborn jupyter

Launch notebook: jupyter notebook socialmediausage.ipynb

Run all cells to generate data and visualizations

​

Results Preview

text
Original: 1200 posts → Cleaned: 1082 posts
Categories: Food, Fashion, Health, Family, Travel, Music, Culture
Top engagement: Fashion (12k+ likes), Food (13k+ likes)
Learnings & Next Steps
Handled real-world data challenges (outliers, skewed distributions)

Future: Add NLP sentiment analysis, Streamlit dashboard, real API data
