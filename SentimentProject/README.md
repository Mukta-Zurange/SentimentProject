Employee Sentiment Analysis Project
Project Overview

This project analyzes employee messages to assess sentiment and engagement. The dataset contains the following columns: subject, body, date, from (employee email).

The analysis includes:

Sentiment labeling (Positive, Negative, Neutral)

Exploratory Data Analysis (EDA) and visualizations

Monthly sentiment scoring per employee

Employee ranking (top positive and negative employees)

Flight risk identification

Linear regression modeling for sentiment trends

Folder Structure

EmployeeSentimentProject/
├─ code/ (Jupyter notebook with all analysis)
│ └─ Sentiment.ipynb
├─ data/ (Dataset)
│ └─ test(in).csv
├─ visualizations/ (Plots saved as PNG)
├─ outputs/ (CSV outputs)
├─ README.md (Project description and instructions)
├─ requirements.txt (Python packages required)

How to Run

Install the required Python packages using:
pip install -r requirements.txt

Open employee_sentiment_analysis.ipynb in Jupyter Notebook.

Run all cells from start to finish.

Visualizations will be saved in visualizations/ and CSV outputs in outputs/.

Key Insights

Top Positive Employees (example): EmployeeA, EmployeeB, EmployeeC
Top Negative Employees (example): EmployeeX, EmployeeY, EmployeeZ
Flight Risk Employees (example): EmployeeP, EmployeeQ, EmployeeR

Replace the examples above with actual names from top_positive_ranked.csv, top_negative_ranked.csv, and flight_risk_employees.csv.

Methodology

Sentiment Labeling: Used TextBlob to classify body text into Positive, Negative, or Neutral.

Scoring: Positive = +1, Negative = -1, Neutral = 0. Aggregated monthly per employee.

Ranking: Top 3 positive and negative employees per month, sorted by score and alphabetically.

Flight Risk: Any employee with ≥4 negative messages in a rolling 30-day window is flagged.

Predictive Modeling: Linear regression using features such as message count, average message length, and average word count to predict monthly sentiment scores.