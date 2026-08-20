# 🍽️ Zomato Customer Experience & Review Analytics

## 📌 Project Overview

Customer reviews contain valuable information about how users experience a food-delivery platform. However, analyzing thousands of reviews manually makes it difficult to identify the most common problems, understand customer sentiment, and determine which issues require the most attention.

This project analyzes **20,000 Zomato customer reviews** using Python, Exploratory Data Analysis (EDA), Natural Language Processing (NLP), sentiment analysis, complaint categorization, text-frequency analysis, helpful-vote analysis, and time-based analysis.

The primary objective of the project is to answer:

> **What are the major causes of customer dissatisfaction on Zomato, which problems have the greatest impact, and where should the company prioritize improvements?**

Rather than assuming the problems in advance, the analysis uses the actual customer reviews to identify recurring issues.

---

# 📊 Data Description

The dataset used in this project contains **20,000 Zomato customer reviews**.

Each review contains information about the customer's rating, written feedback, review date, review time, and helpful votes.

## Dataset Characteristics

| Attribute | Value |
|---|---:|
| Number of Reviews | 20,000 |
| Number of Columns | 6 |
| Missing Values | 0 |
| Duplicate Rows | 0 |

The dataset was structurally clean before analysis. Therefore, no records were unnecessarily removed.

Light preprocessing was performed to prepare the data for EDA and NLP.

---

# 📋 Attribute Information

The dataset contains the following attributes:

### `review_id`

Unique identifier assigned to each customer review.

### `rating`

Customer rating provided on a scale of **1 to 5**.

### `review_text`

The complete written feedback provided by the customer.

### `review_date`

Date on which the review was posted.

### `review_time`

Time at which the review was posted.

### `helpful`

Number of helpful votes received by the review.

---

# 🎯 Business Problem

The main business problem addressed in this project is:

> **Identify the major causes of customer dissatisfaction in Zomato using customer reviews, determine which issues have the greatest importance, and provide data-driven recommendations for improving customer experience.**

The analysis focuses on both customers and the company.

From the customer perspective, the analysis helps identify:

- Common problems faced by customers
- Areas generating dissatisfaction
- Issues with strongly negative sentiment
- Reviews considered useful by other customers

From the business perspective, the analysis helps identify:

- High-frequency customer problems
- High-severity issues
- Areas requiring operational improvement
- Issues that should be prioritized

---

# 🔎 Project Objectives

The major objectives of this project are:

1. Understand the overall distribution of customer ratings.
2. Analyze positive, neutral, and negative reviews.
3. Identify frequently occurring words and phrases.
4. Perform sentiment analysis on customer reviews.
5. Identify major complaint categories.
6. Measure complaint frequency.
7. Analyze complaint sentiment.
8. Analyze helpful votes across complaint categories.
9. Identify high-priority complaint areas.
10. Analyze complaint trends over time.
11. Convert analytical findings into business recommendations.

---

# 🛠️ Technologies Used

The project was developed using:

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **NLTK**
- **Scikit-learn**
- **Jupyter Notebook**
- **GitHub**

---

# 🔄 Project Workflow

```text
Zomato Customer Reviews
          ↓
Data Validation
          ↓
Exploratory Data Analysis
          ↓
Feature Engineering
          ↓
Text Preprocessing
          ↓
Sentiment Analysis
          ↓
Complaint Categorization
          ↓
Multi-Label Complaint Analysis
          ↓
Word & Bigram Analysis
          ↓
Helpful Vote Analysis
          ↓
Complaint Priority Analysis
          ↓
Monthly Trend Analysis
          ↓
Business Insights
          ↓
Business Recommendations



