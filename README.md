# AI vs Human Productivity Analysis and Dashboard

## Project Overview

### Introduction
This project compares AI and human performance on the same kinds of tasks, using an interactive Power BI dashboard.

### About the Dataset
The dataset has 100 task records from 2024 to 2026, covering 5 task types and 3 industries. It is a sample data.

## Research Question
Does using AI reduce task time, errors and cost compared with human work?

## Dataset Information

| Column | Meaning |
|---|---|
| Task Type | Coding, Customer Support, Data Analysis, Design or Writing |
| Industry | Education, Healthcare and Tech |
| Year | 2024, 2025 and 2026 |
| Human Time (hrs) / AI Time (hrs) | Hours taken for the task |
| Human Errors / AI Errors | Number of errors made |
| Human Cost ($) / AI Cost ($) | Cost of the task |
| AI Adoption Rate (%) | Level of AI adoption |

## Objectives
- Compare human and AI time, errors and cost.
- Analyse differences across task types.
- Identify trends across years.
- Present the results in an interactive dashboard.

## Technologies Used
- Power BI
- DAX
- Microsoft Excel

## Data Analysis Performed

### 1. Data Exploration
- Checked the structure, missing values and duplicate rows.
- Found that both cost columns equal hours × $50.

### 2. DAX Measures
Time Saved %, Error Reduction %, Cost Savings and Total Tasks.

### 3. Data Visualization
- **KPI cards:** show the four headline numbers.
- **Clustered column charts:** compare average hours and errors by task type.
- **Line chart:** shows Time Saved % by year.
- **Bar chart:** shows the number of tasks by industry.
- **Slicers:** filter by Industry, Task Type and Year.

## Dashboard
- AI_vs_Human_Dashboard.pbit - PowerBI dashboard file
- dashboard.pdf - image of dashboard
- AI_vs_Human_Pr0ductivity_100rows.xls - Dataset


## Conclusion
- AI took 44.9% less time than humans.
- AI made 62.0% fewer errors.
- Cost savings were $24.5K, mirroring the time saved.
- Time saved was similar across task types (43.8% to 46.9%).
  
Note: These findings are based on a small sample dataset of 100 records and may not apply to real-world situations.
