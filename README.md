Exploratory Data Analysis (EDA) on Retail Sales Data
📘 Project Overview

This project presents an Exploratory Data Analysis (EDA) on retail and warehouse sales data to identify key business insights, sales performance trends, and inventory patterns.
The analysis focuses on understanding how products perform across different regions and channels, revealing relationships between warehouse stock and retail sales behavior.

📊 Dataset Description

The dataset used in this project, Warehouse_and_Retail_Sales.csv, contains historical sales information from both warehouse and retail channels.
It provides valuable insights into sales performance, inventory levels, and profit margins across different product categories and regions.

Key Features in the Dataset:

Date: Represents the time of sale, enabling time-series and trend analysis.

Region / Store: Indicates where the sales occurred, helping identify regional performance differences.

Product Category: Classifies products into various categories for comparative analysis.

Product ID / SKU: A unique identifier assigned to each product for tracking purposes.

Retail Sales: Reflects the sales revenue or quantity generated at retail stores.

Warehouse Sales: Shows the sales or dispatch quantity from warehouse stock.

Profit / Margin: Represents the profitability of each transaction or product.

Inventory Level: Indicates the available quantity of goods, which helps analyze stock and demand balance.

This dataset helps connect warehouse performance with retail output, enabling a better understanding of how product flow impacts overall business success.

📓 Notebook Description

The notebook EDA_on_Retail_Sales_Data.ipynb performs an end-to-end exploratory analysis of the dataset.
It is structured into multiple sections that progressively clean, analyze, and visualize the data to generate meaningful insights.

Key Steps Performed in the Notebook:

Data Loading and Initial Exploration:
The dataset is imported and previewed to understand its structure, data types, and the presence of missing or inconsistent values.

Data Cleaning:
All irregularities such as missing values, duplicates, and inconsistent data formats are handled.
Columns are standardized, and irrelevant data points are removed to maintain dataset quality.

Statistical Summary:
A complete statistical overview of the dataset is generated, including the mean, median, standard deviation, and range for major numerical features such as sales and profits.
These summaries provide a snapshot of how sales are distributed across products and regions.

Data Visualization:
Various charts and graphs are used to visualize the sales distribution, trends over time, and correlations between warehouse and retail sales.
Common visual elements include bar charts, histograms, box plots, and heatmaps, which make the patterns easy to interpret.

Correlation and Relationship Analysis:
The relationships between variables such as warehouse and retail sales, or profit and inventory, are examined.
The analysis identifies whether increased warehouse dispatches lead to higher retail sales and if there is a strong dependency between stock and demand.

Trend Identification:
Seasonal or monthly patterns are identified to understand peak sales periods.
Category-wise and region-wise comparisons highlight which products or areas contribute the most to revenue.

Insights and Findings:
The notebook concludes by summarizing the key insights gained from the analysis.
Examples include top-performing products, underperforming regions, sales volatility, and the correlation between inventory and sales volume.

📈 Summary of Analysis

Through the EDA, several business insights are observed:

Retail and warehouse sales show a positive correlation, indicating efficient stock movement.

Certain product categories consistently outperform others, contributing the majority of total revenue.

Regional sales variations suggest differences in market demand and supply efficiency.

The data highlights seasonal trends, showing sales peaks during specific months or quarters.

A few products or regions may require strategic adjustments due to low profitability or inconsistent performance.

💡 Conclusion

This analysis provides a deeper understanding of how warehouse operations influence retail sales and how product and regional performance can impact overall profitability.
The notebook effectively transforms raw sales data into meaningful insights that can assist in improving decision-making related to inventory management, marketing strategies, and operational planning.
