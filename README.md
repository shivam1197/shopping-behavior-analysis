# Shopping Behavior Analysis Project

## Overview
This project performs an end-to-end analysis of customer shopping behavior using Python. It transforms raw data into actionable insights regarding demographics, purchasing habits, and sales trends.

## What We Have Done
1.  **ETL Pipeline**: Built a robust data pipeline to load, clean, and standardize the dataset.
    *   **Automatic Download**: Integrated `kagglehub` to automatically download the latest version of the dataset.
2.  **Comprehensive Analysis**:
    *   **Demographics**: Analyzed age and gender distributions.
    *   **Sales Performance**: Identified top-selling categories and locations.
    *   **Behavioral Insights**: Examined the impact of subscriptions, ratings, and purchase frequency.
    *   **Advanced Metrics**: Investigated seasonality, payment method preferences, and promo code effectiveness.
3.  **Customer Segmentation**:
    *   **Clustering**: Used K-Means Clustering to group customers into distinct personas based on behavior.
    *   **Insights**: Identified segments like high-spenders vs. occasional shoppers to guide targeted marketing.
4.  **Reproducible Environment**: Set up a dedicated virtual environment with all necessary dependencies frozen in `requirements.txt`.

## Why We Did It
*   **Understand the Customer**: To gain a deep understanding of who the customers are and what drives their purchasing decisions.
*   **Drive Business Decisions**: To provide data-backed recommendations for:
    *   **Marketing**: Targeting specific demographics and seasons.
    *   **Inventory**: Stocking up on high-demand categories.
    *   **Retention**: Leveraging subscription and loyalty insights.
*   **Ensure Quality**: To demonstrate a clean, professional, and error-free data analysis workflow.

## Visualization Strategy
We chose specific chart types to best represent the underlying data patterns:
*   **Histograms (Age, Purchase Amount)**: Used to show the *distribution* of continuous variables. This helps us see if the data is skewed (e.g., mostly young customers) or normally distributed.
*   **Count Plots (Gender, Payment Method)**: Ideal for comparing the *frequency* of categorical variables. It gives a quick visual estimate of the most popular categories.
*   **Bar Charts (Sales by Category, Seasonality)**: Best for comparing *aggregated values* (like total sales or average rating) across different groups. They provide a clear, readable comparison.
*   **Box Plots (Subscription vs. Spend, Promo Impact)**: Chosen to display *statistical distributions* (median, quartiles, outliers) across groups. This reveals not just the average, but the spread and consistency of spending behavior.
*   **Violin Plots (Frequency vs. Spend)**: Similar to box plots but also show the *probability density* of the data at different values, useful for seeing the shape of the distribution for each frequency segment.

## Setup & Usage
1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
2.  **Run the Analysis**:
    Open `shopping_behavior_analysis.ipynb` in Jupyter Notebook or VS Code.
    *   The notebook will automatically download the dataset using `kagglehub` upon execution.
    *   A pre-executed version with all outputs is available as `shopping_behavior_analysis_executed.ipynb`.
