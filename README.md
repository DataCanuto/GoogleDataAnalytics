# Google Data Analytics Capstone: Fitness Tracker Analysis



This repository contains the final capstone project for the **Google Data Analytics Professional Certificate** by Coursera. The project analyzes fitness tracker data from 30 anonymous users to uncover patterns and insights about user behavior. The entire analysis was conducted using **Python** and the **pandas** library.

---

## 1. Project Goal

The goal of this analysis is to explore, clean, and analyze daily and hourly fitness tracker data to understand how users engage with their devices. The final insights are used to provide data-driven recommendations for improving the user experience and driving engagement.

---

## 2. The Dataset

The data is from the **FitBit Fitness Tracker Data** dataset, which contains information from 30 Fitbit users over a 30-day period. The analysis focuses on two main sets of files:

* **`dailyActivity`**: Provides a daily summary of user activity (TotalSteps, Calories, etc.).
* **`hourlyActivity`**: Provides granular, hourly data for Calories, Intensities, and Steps, split across multiple files.

---

## 3. Analysis Process

The project followed the Google Data Analytics framework: **Ask, Prepare, Process, Analyze, Share, and Act**.

### 3.1. Data Preparation and Processing

**Hourly Activity Data:**
The hourly information was distributed across three different file types (calories, intensities, steps) and two different time periods.

* **Importing:** Used `pandas` to read all six CSV files.
* **Merging:** The three metric files (calories, intensities, steps) for the first time period (3.12.16 - 4.12.16) were merged on `Id` and `ActivityHour`. This was repeated for the second time period (4.12.16 - 5.12.16).
* **Concatenating:** The two merged DataFrames from both time periods were concatenated to create one master `hourlyActivity` dataset.
* **Cleaning & Transformation:**
    * The `ActivityHour` column was converted to the `datetime` format.
    * **Feature Engineering:** New columns `date` and `hour` were created by splitting the `ActivityHour` timestamp to allow for more granular aggregation.
    * Duplicates and null values were checked and handled.
    * Outliers (defined as values greater or less than 3 standard deviations from the mean) were identified and removed to ensure a more accurate analysis.

**Daily Activity Data:**
* The `dailyActivity` file was imported, cleaned, and formats were corrected (e.g., `ActivityDate` to `datetime`).

### 3.2. Exploratory Data Analysis (EDA)

* Data was grouped by user (`Id`) and date/hour to explore patterns.
* Histograms were plotted to check the frequency distribution of user activity.
* Correlations between variables were calculated.
* Hourly, daily, and weekly trends were plotted to visualize user behavior.

---

## 4. Key Findings & Insights

1.  **Strong Correlation:** The `dailyActivity` data showed a **strong positive correlation between TotalSteps and Calories burned**, confirming that walking and running are key drivers of calorie expenditure.

2.  **Data Completeness:** The `hourlyActivity` dataset appears to be more complete. Its frequency distribution showed a larger concentration of users with **60+ days** of recorded data, whereas the `dailyActivity` dataset's distribution was centered around **45 days**. This suggests the hourly data provides a more reliable and comprehensive view of user habits.

3.  **Weekly Usage:** The `hourlyActivity` plots revealed a **better, more consistent distribution of user activity** throughout the week, with fewer extreme outliers compared to the daily summary data.

4.  **Hourly Patterns:** Analysis of hourly distributions for calories, intensities, and steps identified clear **peak activity times** for users, generally in the late afternoon and evening (post-work hours).

---

## 5. Recommendations & Future Work

Based on the analysis, the following actions are recommended to improve the FitBit app and user engagement:

* **Actionable Insight:** Create an automated data pipeline that sends a **monthly "congratulations" message** to users, informing them of which percentile they fall into for `TotalSteps` or `Calories` compared to the user base.
* **Engagement:** Implement a recognition system that congratulates users who achieve the highest monthly totals for `TotalSteps`, `Calories`, or total active minutes.
* **Gamification:** Define weekly goals based on the observed activity peaks to create a reward system, encouraging users to be consistently active.

**Future analytic work could include:**

* **Machine Learning:** Explore the use of this data to train a model to predict user activity levels or identify users at risk of churn.
