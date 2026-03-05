# SQL Data Cleaning Project – Layoffs Dataset

## Project Overview
This project focuses on cleaning and preparing a real-world layoffs dataset using SQL. The dataset contains information about company layoffs across different industries and locations.

The goal of this project was to transform raw data into a clean and structured format suitable for analysis.

## Dataset
Source: Kaggle Layoffs Dataset

The dataset includes:
- Company name
- Location
- Industry
- Total layoffs
- Percentage laid off
- Date
- Company stage
- Country
- Funds raised

## Tools Used
SQL (MySQL)

## Data Cleaning Steps

### 1. Removing Duplicates
Used the `ROW_NUMBER()` window function to identify duplicate rows and removed them using a staging table.

### 2. Standardizing Data
- Trimmed extra spaces from company names
- Standardized industry names (e.g., Crypto variations)
- Cleaned country names
- Converted date format using `STR_TO_DATE`

### 3. Handling Missing Values
- Replaced blank values with NULL
- Filled missing industry values using self join based on company and location

### 4. Removing Unnecessary Data
- Removed rows where both `total_laid_off` and `percentage_laid_off` were NULL
- Dropped temporary helper columns used during cleaning

## Outcome
The final cleaned dataset is structured and ready for further data analysis and visualization.

