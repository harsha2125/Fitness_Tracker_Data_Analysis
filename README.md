# Fitness Tracker Data Analysis

## 📌 Project Description
This project performs an end-to-end analysis of Fitbit fitness tracker data to understand user activity patterns, sleep behavior, heart rate intensity, and calorie expenditure.

Multiple datasets were cleaned, transformed, and merged into a unified master dataset. Heart rate data recorded at second-level granularity was aggregated into daily averages to align with activity and sleep records.

Advanced feature engineering techniques such as weekday classification, weekend identification, calorie efficiency (calories per step), and user activity segmentation were applied to extract meaningful behavioral insights.

The project demonstrates strong data preprocessing, multi-source data integration, exploratory data analysis (EDA), and segmentation skills relevant to real-world Data Analyst roles.

---

## 📊 Datasets Used
- dailyActivity_merged.csv  
- sleepDay_merged.csv  
- heartrate_seconds_merged.csv  
- weightLogInfo_merged.csv  

---

## 🧹 Data Cleaning & Processing
- Converted date columns to datetime format  
- Removed duplicate records  
- Checked and handled missing values  
- Aggregated heart rate data from seconds to daily average  
- Merged datasets using `Id` and `Date`  

---

## 🛠 Feature Engineering
- Extracted `Weekday` from date  
- Created `Is_Weekend` indicator  
- Calculated `Calories_per_Step` efficiency metric  
- Performed `Activity_Level` segmentation  

---

## 📈 Analysis Performed
- Steps vs Calories relationship  
- Sleep vs Steps analysis  
- Heart Rate vs Calories analysis  
- Weekend vs Weekday comparison  
- User Activity Segmentation and comparison  

---

## 🔍 Key Insights
- Step count strongly influences calorie burn.  
- Highly active users exhibit higher average heart rate.  
- Majority of users fall under Low Active category.  
- Weekend activity is slightly lower compared to weekdays.  
- Activity intensity plays a major role in calorie expenditure.  

---

## 🛠 Tools & Technologies Used
- Python  
- Pandas  
- NumPy  
- Seaborn  
- Matplotlib  
- Google Colab  
- Power BI  

---

## 🚀 Project Status
Completed end-to-end data analysis including data cleaning, integration, feature engineering, segmentation, visualization, and insight generation.
