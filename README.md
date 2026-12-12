# DARWIN Dataset Analysis: Handwriting Differences in Healthy Participants and Alzheimer's Patients

## Question
- What are the mean and median handwriting times (total time, air time, paper time) for Alzheimer's patients and healthy participants?

## Data source
- Dataset: DARWIN (handwriting data from 174 participants; task is distinguishing Alzheimer's disease patients from healthy people)
- Page: https://archive.ics.uci.edu/dataset/732/darwin
- File used: https://archive.ics.uci.edu/static/public/732/data.csv
- Size and format: data.csv, about 723 KB, 174 rows, 452 columns
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Citation: Fontanella, F. (2022). DARWIN [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55D0K

## Methods
- Loaded pandas and matplotlib.
- Columns used - ID, total_time1, air_time1, paper_time1, class
- Comparison was done manually by inspecting the mean and median values from .describe() method

## Three findings
1. Alzheimer's patients had higher mean and median handwriting times than healthy participants.
2. The dataset does not list units or definitions or type of script for handwriting. Some language scripts could take longer to write than others.
3. Handwriting measurements are low-cost and may show associations with biomarkers elevated in AD.

## What I learned
- df.shape lists the number of row and column entries
- df["class"].value_counts() lists total number of participants in each group
- df["column"].isna().sum() lists the total number of missing values in the selected column
- df.describe() lists the statistics of the selected dataset
- Created Github repository, modified README markdown file, and modified Jupyter notebook 

## Relevance to my target role
- Non-invasive digital measurements such as handwriting must be inspected for usefulness in clinical studies.
