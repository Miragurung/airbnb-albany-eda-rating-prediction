Project Title:  Exploratory Data Analysis and Rating Prediction for Airbnb Listings in Albany, NY

Abstract
This project performs a comprehensive analysis of Albany's Airbnb market using listing and review data sourced from InsideAirbnb. Raw datasets were subjected to rigorous cleaning and preprocessing, including handling missing values, standardizing formats, and correcting data inconsistencies. Exploratory Data Analysis (EDA) revealed key patterns in pricing distributions by room type and neighbourhood (ward), identified price outliers, and tracked review activity trends over time. A significant component involved Natural Language Processing (NLP), specifically sentiment analysis using NLTK VADER on guest reviews, which showed predominantly positive feedback. Feature engineering created valuable predictors such as host tenure, amenity counts, and average review sentiment per listing. Finally, machine learning classification models (Logistic Regression and Random Forest) were developed and evaluated to predict whether a listing achieves a high guest rating (>= 4.7). The Random Forest model demonstrated strong performance (approx. 91% accuracy, 0.91 AUC), highlighting average review sentiment, location, and review volume as key drivers of high ratings. This project successfully transformed raw Airbnb data into actionable insights for understanding market dynamics and guest satisfaction in Albany.

Problem Statement
Airbnb provides extensive raw data regarding listings and customer reviews, but its unstructured and often messy nature presents challenges for direct analysis. Stakeholders such as hosts, potential guests, and urban analysts lack readily available, data-driven insights into the factors influencing listing success, pricing dynamics, and guest experiences within specific markets like Albany. This project addresses the need to process, clean, and analyze this raw data to uncover meaningful patterns, particularly focusing on identifying the characteristics associated with highly-rated listings and quantifying guest sentiment.



Objectives
The primary objectives of this project were to:
Clean and preprocess the listings.csv and reviews.csv datasets for Albany, handling missing values and standardizing data types.
Perform Exploratory Data Analysis (EDA) to measure and visualize key distributions, including:
Price distribution overall, by room type, and by neighbourhood (neighbourhood_cleansed).
Listing distribution across neighbourhoods.
Review volume distribution and trends over time.
Geographic distribution of listings.
Identify potential price outliers.
Conduct sentiment analysis on guest reviews using NLTK VADER to quantify overall sentiment and calculate an average sentiment score per listing.
Engineer relevant features from the data, such as host tenure, amenity counts, review recency, and description length.
Develop and evaluate machine learning models (Logistic Regression, Random Forest) to classify listings as "Highly Rated" (review score >= 4.7) versus "Not Highly Rated".
Identify and interpret the key features that are most predictive of a listing receiving high ratings.
Provide a summary of actionable insights derived from the analysis.

Dataset Description (Albany – InsideAirbnb)
listings.csv: Listing-level attributes (id, host, location, room type, beds, amenities, price, review scores, etc.).


reviews.csv: Review text with listing id and date.


Methodology
Data Acquisition: Utilized listings.csv and reviews.csv for Albany from InsideAirbnb. The neighbourhoods.csv file was examined but deemed redundant.
Data Cleaning & Preprocessing:
Standardized column names (lowercase, underscores).
Parsed and converted the price column to numeric, imputing missing values using grouped medians (by neighbourhood_cleansed, room_type) and the overall median.
Converted count columns (bedrooms, bathrooms, beds) to numeric, imputing missing values with grouped and overall medians.
Converted relevant date columns (last_scraped, host_since, first_review, last_review, reviews.date) to datetime objects.
Dropped irrelevant or empty columns (license, calendar_updated, neighbourhood_group_cleansed, original neighbourhood).
Handled remaining missing values in text fields (""), categorical host info ("Unknown"), boolean flags (mode), and estimated_revenue (median). Missing review scores/dates for listings with no reviews were correctly kept as NaN/NaT.
Feature Engineering:
Calculated host_seniority_days and days_since_last_review.
Parsed the amenities string to create amenity_count and binary flags (has_wifi, has_kitchen, etc.).
Calculated description_length.
Created has_review_scores flag.
Sentiment Analysis:
Cleaned the reviews['comments'] column (filled missing, ensured string type).
Applied NLTK VADER's SentimentIntensityAnalyzer to calculate a compound sentiment score for each review.
Calculated the avg_sentiment_score per listing and merged it into the listings dataframe, filling with 0 (neutral) for listings with no reviews.
Exploratory Analysis & Visualization:
Generated histograms for price, review counts, individual sentiment scores, and average sentiment scores.
Created bar charts for room type distribution, neighbourhood listing counts, and average prices by room type/neighbourhood.
Plotted reviews vs. price using a scatter plot.
Visualized geographic listing distribution using a scatter plot colored by price.
Plotted the monthly trend of review volume over time.
Identified price outliers using summary statistics and sorting.
Modeling (Classification):
Defined the target variable is_highly_rated (1 if review_scores_rating >= 4.7, else 0).
Filtered the dataset to include only listings with review scores (380 listings).
Selected relevant features (43 initial features).
Split data into 80% training and 20% testing sets using stratification.
Preprocessed features using ColumnTransformer: One-Hot Encoding for categorical variables and Standard Scaling for numerical variables.
Trained a baseline Logistic Regression model.
Trained a Random Forest Classifier model (with class_weight='balanced').
Evaluated models using Accuracy, Weighted Precision/Recall/F1-Score, ROC AUC, Classification Reports, and Confusion Matrices.
Extracted and visualized feature importances from the Random Forest model.

Project Conclusion and Summary
This project successfully processed and analyzed Airbnb data for Albany, NY, transforming raw data from InsideAirbnb (listings.csv, reviews.csv) into actionable insights.
1. Data Cleaning & Preparation:
Standard cleaning steps were applied (column names, data types).
Critical missing values (price, beds, bedrooms, bathrooms) were imputed using median strategies.
Review data was cleaned, and sentiment analysis was set up using NLTK VADER.
Other missing values (host info, text fields) were handled appropriately (filled with "Unknown", 0, or empty strings). Listings without reviews (67) were identified, and their missing review scores/dates were correctly left as NaN/NaT.
2. Exploratory Data Analysis (EDA):
Price: The distribution is right-skewed, with a median price of $93.00 and a mean of $119.04. 'Entire home/apt' listings are significantly more expensive on average ($137.72) than 'Private room' ($67.57). Outliers exist, with the most expensive listing at $1486.
Neighbourhoods: Analysis of the neighbourhood_cleansed column revealed 15 distinct wards. [Mention the top 1-2 wards by listing count or average price based on corrected Cell 15 output, e.g., "The SIXTH WARD had the most listings, while the FOURTEENTH WARD had the highest average price among the top listings."]
Reviews: Most listings have few reviews, following a long-tail distribution. Review activity shows an upward trend over time, with a noticeable dip around 2020.
Sentiment: Individual reviews are overwhelmingly positive (mean VADER score ~0.77). The average sentiment score per listing (excluding those with no reviews) is also strongly positive (mean ~0.77 based on the non-zero scores).
3. Feature Engineering:
New features were created, including host_seniority_days, days_since_last_review, amenity_count, flags for common amenities (has_wifi, etc.), description_length, has_review_scores, and crucially, avg_sentiment_score per listing.
4. Modeling: Predicting Highly Rated Listings (>= 4.7):
A classification task was defined to predict if a listing would be highly rated, focusing on the 380 listings with existing scores.
A baseline Logistic Regression model achieved good performance (Accuracy: 0.84, ROC AUC: 0.90).
An improved Random Forest Classifier (with class_weight='balanced') performed significantly better (Accuracy: 0.91, ROC AUC: 0.91), showing strong precision (0.93) for the 'Not Highly Rated' class and excellent recall (0.98) for the 'Highly Rated' class.
5. Key Drivers of High Ratings (Feature Importance):
The Random Forest model identified the avg_sentiment_score as the single most important predictor of high ratings.
Other significant factors included location (longitude, latitude), review volume (number_of_reviews, number_of_reviews_ltm), number of amenities (amenity_count), host experience (host_seniority_days), and availability patterns.
Overall Insights & Fulfillment of Objectives:
Price distributions by room type and neighbourhood were successfully visualized.
Guest sentiment was quantified (average score) and identified as a key predictor of ratings. Its distribution was summarized.
Outliers in price were identified.
The analysis provides insights for hosts (e.g., positive sentiment strongly correlates with high ratings, amenities matter) and travelers (can compare average prices/ratings by neighbourhood). [Optionally add more specific insights based on your EDA/Importance results].
The project demonstrates the value of cleaning messy data and using EDA combined with basic ML modeling to extract meaningful patterns from Airbnb data.
