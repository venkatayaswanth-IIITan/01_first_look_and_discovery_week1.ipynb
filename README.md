# README.md

## FlyRank ML Internship – Week 1: First Look & Data Discovery

## Project Overview

This project is the **Week 1 assignment** of the FlyRank Machine Learning Internship. The objective is to understand a real-world Machine Learning pipeline, explore an anonymized SEO dataset, and discover meaningful insights using Python and Pandas without building any custom models.

The notebook demonstrates how a complete ML workflow is executed—from data preparation to model evaluation—and introduces exploratory data analysis (EDA) techniques to validate or challenge common SEO assumptions.

---

## Objectives

* Understand the structure of a real ML pipeline.
* Learn how feature engineering is performed.
* Compare a rule-based baseline with Machine Learning models.
* Explore the dataset using Pandas.
* Perform one independent data discovery and document observations.

---

## Dataset

The notebook uses an anonymized SEO dataset provided by FlyRank.

**Dataset Size**

* **Rows:** 30,000
* **Columns:** 44

Some important features include:

* content_id
* client_id
* search_volume
* impressions_90d
* ctr
* avg_position
* position_tier
* content_type
* competition
* word_count
* content_age_days
* trend_direction

---

## Technologies Used

* Python 3
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Google Colab

---

## Project Workflow

```
Raw Dataset
      │
      ▼
Data Preparation
      │
      ▼
Feature Engineering
      │
      ▼
Baseline Rule
      │
      ▼
Train ML Models
      │
      ▼
Model Evaluation
      │
      ▼
Generate Reports
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Week-1 Discovery
```

---

## Machine Learning Pipeline

The notebook automatically executes the following steps:

### Step 1 – Data Preparation

* Cleans the dataset
* Creates feature vectors
* Processes 30,000 records

---

### Step 2 – Baseline Model

A simple rule-based approach is created to prioritize pages for refresh.

Purpose:

* Establish a benchmark
* Compare against Machine Learning models

---

### Step 3 – Model Training

The following models are trained:

* Logistic Regression
* Decision Tree
* Random Forest

The best-performing model is selected automatically.

---

### Step 4 – Evaluation

The models are evaluated using ranking metrics such as:

* Precision@50
* Refresh Queue
* Performance Charts
* Markdown Report

---

### Step 5 – Report Generation

The pipeline automatically generates:

* PDF Report
* Refresh Queue CSV
* Model Results
* Charts
* Markdown Summary

---

## Exploratory Data Analysis (EDA)

Three data discoveries are performed.

### Discovery A

**Question**

Does higher search volume always result in higher page impressions?

**Finding**

The correlation between **search_volume** and **impressions_90d** is nearly zero, indicating that keyword search volume alone does not strongly predict page traffic.

---

### Discovery B

**Question**

How does search position affect Click-Through Rate (CTR)?

**Finding**

Pages ranked on the first page receive significantly higher CTR compared to pages appearing deeper in search results.

---

### Discovery C

**Question**

Does longer content perform better?

**Finding**

Median word counts for growing and declining pages are very similar, suggesting that content length alone is not a reliable ranking factor.

---

## My Week-1 Discovery

### Research Question

Does average search position relate to Click-Through Rate (CTR)?

### Method

* Loaded the dataset using Pandas.
* Calculated the Pearson correlation between `avg_position` and `ctr`.

### Observation

Pages with better average search positions generally achieve higher click-through rates. This indicates a directional relationship between ranking position and user engagement within this dataset.

> This observation is based only on the provided anonymized dataset and should not be interpreted as a universal rule.

---

## Files Generated

After running the notebook, the following files are created:

```
outputs/
│
├── refresh_queue.csv
├── model_report.md
├── flyrank_refresh_model_results.pdf
├── model_results.json
└── charts/
```

---

## Key Learnings

* Understood the end-to-end Machine Learning workflow.
* Learned how feature engineering prepares data for models.
* Compared a rule-based system with Machine Learning models.
* Performed exploratory data analysis using Pandas.
* Interpreted correlations and trends from real-world SEO data.
* Generated reports automatically using the ML pipeline.

---

## Conclusion

This Week-1 task introduced the complete lifecycle of a Machine Learning project using a real-world SEO dataset. The project demonstrated how data preprocessing, model training, evaluation, and exploratory analysis work together to produce meaningful business insights. It also emphasized the importance of validating assumptions using data rather than relying solely on intuition.

---

## Author

**Chatakondu Venkata Yaswanth**
B.Tech – Computer Science and Engineering
IIIT Kottayam
FlyRank Machine Learning Internship – Week 1
