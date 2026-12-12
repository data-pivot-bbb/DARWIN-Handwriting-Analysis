# Title

<!-- "DARWIN Dataset Analysis: Handwriting Differences in Healthy and Alzheimer's patients". -->

## Question

<!-- What question did you ask of the data? -->
- What are the mean and median handwriting times (total time, air time, paper time) for Alzheimer's patients and healthy participants

## Data source

- Dataset: DARWIN (handwriting data from 174 participants; task is distinguishing Alzheimer's disease patients from healthy people)
- Page: https://archive.ics.uci.edu/dataset/732/darwin
- File used: https://archive.ics.uci.edu/static/public/732/data.csv
- Size and format: data.csv, about 723 KB, 174 rows, 452 columns
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Citation: Fontanella, F. (2022). DARWIN [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55D0K

## Methods

<!-- What did you load, which columns did you use, and how did you compare the groups? -->
Loaded pandas and matplotlib.
Columns used - ID, total_time1, air_time1, paper_time1, class
Comparison was done manually by inspecting the mean and median values from .describe() method

## 3 findings

1. Alzheimer's patients had higher mean and median handwriting times than healthy participants.
2. <!-- your finding -->
3. <!-- your finding -->

## What I learned

<!-- One or two sentences about the Python or GitHub skill you practiced. -->

## Relevance to my target role

<!-- How does this tiny project speak to MSL, medical writing, regulatory affairs, biomarker science, or patent intelligence? -->
