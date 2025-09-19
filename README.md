# CORD-19 Metadata Analysis & Streamlit App

## Overview
This project analyzes the **CORD-19 research dataset** (`metadata.csv`) and presents key insights through a simple **Streamlit web application**.  
It covers data exploration, cleaning, visualization, and interactive dashboards.

## Learning Objectives
- Practice loading and exploring a real-world dataset.
- Apply basic data cleaning techniques.
- Create meaningful visualizations.
- Build an interactive web application using Streamlit.
- Present insights effectively.

## Dataset
The dataset used is **metadata.csv** from the CORD-19 collection.  
It contains information about COVID-19 research papers, including:
- Paper titles and abstracts  
- Publication dates  
- Authors and journals  
- Source information  

Dataset source: [CORD-19 on Kaggle](https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge)

Sample Dataset

The file metadata_sample.csv (first 1000 rows) is provided so the code can run quickly and be shared on GitHub.

## Tools & Requirements
- Python 3.7+
- [pandas](https://pandas.pydata.org/)  
- [matplotlib](https://matplotlib.org/)  
- [seaborn](https://seaborn.pydata.org/)  
- [wordcloud](https://github.com/amueller/word_cloud)  
- [streamlit](https://streamlit.io/)  

Install all dependencies with:
```bash
pip install pandas matplotlib seaborn wordcloud streamlit

Project Structure
Frameworks_Assignment/
│── metadata.csv          # Dataset
│── script.py             # Data analysis & visualization
│── app.py                # Streamlit web app
│── README.md             # Project documentation

Running the Project
1. Data Analysis (script.py)
Run the analysis script to generate visualizations:
python script.py

2. Streamlit App (app.py)
Start the interactive web app:
streamlit run app.py

Then open the URL shown in your terminal:
Local: http://localhost:8501

Example Insights
1. Most papers were published in 2020 during the early pandemic surge.
2. Word clouds highlight common keywords in paper titles and abstracts.
3. Top journals contributed heavily to COVID-19 research output.

Author
Assignment completed by Eunice Fagbemide as part of PLP Week 8 Frameworks Assignment.