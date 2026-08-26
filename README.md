# Twitter Conversation Toxicity Analysis using PySpark

## Overview

This project analyzes Twitter conversation data using **Apache Spark and PySpark** to explore patterns in conversation engagement and toxicity.

The project demonstrates data cleaning, exploratory data analysis, feature engineering, aggregation, filtering, and querying using both the **PySpark DataFrame API and Spark SQL**.

## Technologies Used

* Python
* PySpark
* Apache Spark
* Spark SQL
* Jupyter Notebook / Google Colab

## Dataset

The dataset contains more than **28,000 Twitter conversation records** with attributes related to:

* User activity
* Conversation length
* Number of participants
* Author engagement
* Toxic replies
* Conversation toxicity

## Project Workflow

1. Initialized a Spark session
2. Loaded the dataset into a Spark DataFrame
3. Examined schema and descriptive statistics
4. Handled missing values
5. Removed duplicate records
6. Engineered toxicity-related features
7. Compared toxic and non-toxic conversations
8. Applied conditional filtering using PySpark
9. Exported filtered results
10. Repeated and validated filtering using Spark SQL

## Key Findings

* After data cleaning, **28,818 conversation records** remained.
* **7,205 conversations** contained toxic replies.
* **21,613 conversations** were classified as non-toxic.
* Toxic conversations averaged approximately **17.88 messages**.
* Non-toxic conversations averaged approximately **5.41 messages**.
* Authors participated more frequently in toxic conversations, averaging approximately **2.25 replies**, compared with approximately **1.05 replies** in non-toxic conversations.
* The analysis suggests an association between conversation toxicity, conversation length, and author engagement.

## Skills Demonstrated

* PySpark DataFrame operations
* Spark SQL
* Exploratory Data Analysis
* Data Cleaning
* Feature Engineering
* Data Aggregation
* Conditional Filtering
* Distributed Data Processing

## Notebook

The complete analysis is available in:

`twitter-toxicity-analysis-pyspark.ipynb`


