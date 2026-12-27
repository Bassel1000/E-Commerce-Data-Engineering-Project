<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/banner-light.svg" />
  <img alt="E-COMMERCE LAKEHOUSE — Neo-Pharaonic Cyber-Cartouche" src="./.github/assets/banner-dark.svg" width="100%" />
</picture>

<br />

![Azure](https://img.shields.io/badge/Azure-Data%20Factory%20V2-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=microsoftazure)
![SQL](https://img.shields.io/badge/SQL-Azure%20SQL%20DB-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=microsoftsqlserver)
![BI](https://img.shields.io/badge/BI-Power%20BI-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=powerbi)
![Python](https://img.shields.io/badge/Python-SVR%20Modeling-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=python)
[![Portfolio](https://img.shields.io/badge/Portfolio-bassel1000.github.io-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=google-chrome)](https://bassel1000.github.io/)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/plaque-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/plaque-light.svg" />
  <img alt="End-to-end Microsoft Azure Data Factory V2 ETL pipeline into normalized Azure SQL, SVR predictive modeling, and Power BI dashboards." src="./.github/assets/plaque-dark.svg" width="100%" />
</picture>

<p>
  <a href="#overview"><b>I · Overview</b></a> ·
  <a href="#key-objectives"><b>II · Key Objectives</b></a> ·
  <a href="#datasets-overview"><b>III · Datasets Overview</b></a> ·
  <a href="#data-engineering-process"><b>IV · Data</b></a> ·
  <a href="#sql-querying-and-analysi"><b>V · SQL</b></a> ·
  <a href="#exploratory-data-analysi"><b>VI · Exploratory</b></a> ·
  <a href="#machine-learning"><b>VII · Machine Learning</b></a> ·
  <a href="#key-outcomes-and-busines"><b>VIII · Key</b></a>
</p>

</div>

<br />

<a id="overview"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-overview-light.svg" />
  <img alt="I · Overview" src="./.github/assets/sec-overview-dark.svg" width="100%" />
</picture>

This project aims to develop a data engineering and analytics pipeline to process e-commerce transaction data, generate actionable insights, and optimize business decisions. It integrates **Microsoft Azure** tools and **machine learning** techniques to deliver a seamless, data-driven solution.

<br />

<a id="key-objectives"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-key-objectives-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-key-objectives-light.svg" />
  <img alt="II · Key Objectives" src="./.github/assets/sec-key-objectives-dark.svg" width="100%" />
</picture>

- Automate data ingestion, transformation, and storage using **Azure Data Factory**.
- Clean and preprocess datasets for accurate analysis.
- Perform advanced SQL querying and exploratory data analysis.
- Visualize insights using **Power BI** dashboards.
- Apply machine learning to predict sales trends.

<br />

<a id="datasets-overview"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-datasets-overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-datasets-overview-light.svg" />
  <img alt="III · Datasets Overview" src="./.github/assets/sec-datasets-overview-dark.svg" width="100%" />
</picture>

The analysis used four datasets:
1. **Customers Table:** Customer demographics and segmentation.
2. **Invoices Table:** Transaction records with timestamps.
3. **InvoiceItems Table:** Product details per transaction.
4. **Products Table:** Product descriptions and pricing.

<br />

<a id="data-engineering-process"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-data-engineering-process-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-data-engineering-process-light.svg" />
  <img alt="IV · Data Engineering Process" src="./.github/assets/sec-data-engineering-process-dark.svg" width="100%" />
</picture>

### Data Cleaning
Key cleaning steps for ensuring dataset quality:
- **Customers Table:** Removed missing values and converted `CustomerID` to string.
- **Invoices Table:** Fixed `InvoiceDate` to datetime format.
- **InvoiceItems Table:** Removed negative quantities and recalculated `TotalPrice`.
- **Products Table:** Removed invalid stock codes.

### Infrastructure Setup
Utilized the following Azure resources:
1. **Azure Storage Account:** Hosted the raw CSV datasets.
2. **Azure SQL Server & Database:** Stored cleaned and transformed data.
3. **Azure Data Factory:** Automated data flow from ingestion to SQL storage.

### Azure Data Factory Pipeline
- Designed separate data flows for each dataset.
- Orchestrated pipeline ensured sequential loading of datasets into SQL tables.

<br />

<a id="sql-querying-and-analysi"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-sql-querying-and-analysi-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-sql-querying-and-analysi-light.svg" />
  <img alt="V · SQL Querying and Analysis" src="./.github/assets/sec-sql-querying-and-analysi-dark.svg" width="100%" />
</picture>

Created a unified table (`SalesSummary`) to streamline analysis:
- **Sales per Customer:** Aggregated total sales by customer.
- **Top-Selling Products:** Identified most purchased items.
- **Sales Trends:** Analyzed invoices over specific timeframes.

Sample Query:
```sql
SELECT StockCode, Description, SUM(Quantity) AS TotalQuantitySold
FROM SalesSummary
GROUP BY StockCode, Description
ORDER BY TotalQuantitySold DESC;
```

<br />

<a id="exploratory-data-analysi"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-exploratory-data-analysi-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-exploratory-data-analysi-light.svg" />
  <img alt="VI · Exploratory Data Analysis (EDA)" src="./.github/assets/sec-exploratory-data-analysi-dark.svg" width="100%" />
</picture>

We conducted EDA to uncover patterns and trends in customer behavior, product performance, and sales. These insights are crucial for strategic decision-making in marketing, inventory management, and product development.

### Key Insights
1. **Market Analysis:**  
   - The UK dominates sales, accounting for 89% of transactions.  
   - Other European markets like Germany and France show growth potential.

2. **Product Performance:**  
   - The product "PAPER CRAFT, LITTLE BIRDIE" is the top-seller, reflecting high customer demand for event and party supplies.  
   - Other high-performing categories suggest opportunities for themed promotions and inventory optimization.

3. **Sales Trends:**  
   - Sales peak in November, likely due to holiday shopping, with steady growth observed throughout the year.  
   - Analysis of non-peak periods can help optimize marketing strategies.

4. **Pricing Insights:**  
   - Most transactions involve lower-priced items. This suggests opportunities for upselling, bundling, or promotions targeting higher-value products.

<br />

<a id="machine-learning"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-machine-learning-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-machine-learning-light.svg" />
  <img alt="VII · Machine Learning" src="./.github/assets/sec-machine-learning-dark.svg" width="100%" />
</picture>

We applied machine learning to predict sales trends and enhance decision-making capabilities. Key tools and techniques include:

### Libraries Used
- **NumPy**: Numerical computations.  
- **Pandas**: Data manipulation.  
- **Scikit-learn**: Machine learning model training and evaluation.

### Workflow
1. **Data Loading:** Loaded the cleaned datasets.  
2. **Data Splitting:** Divided the data into training and testing sets using `train_test_split`.  
3. **Feature Scaling:** Standardized features with `StandardScaler`.  
4. **Model Training:** Trained a Support Vector Classifier (SVC).  
5. **Evaluation:** Measured model performance using accuracy scores.

<br />

<a id="key-outcomes-and-busines"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-key-outcomes-and-busines-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-key-outcomes-and-busines-light.svg" />
  <img alt="VIII · Key Outcomes and Business Impact" src="./.github/assets/sec-key-outcomes-and-busines-dark.svg" width="100%" />
</picture>

### Data-Driven Insights
- **Market Focus:** The UK is the primary market, warranting targeted campaigns and investments.
- **Inventory Management:** Insights into top-selling products enable better stock planning.
- **Sales Optimization:** Analysis of sales trends and pricing supports revenue growth strategies.

### Dashboards
- Built interactive dashboards using **Power BI** to present:
  - Customer demographics.
  - Sales trends and forecasts.
  - Product performance metrics.

### Thank You
Feel free to explore this repository.

<br />

<div align="center">

<a href="https://bassel1000.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./.github/assets/footer-light.svg" />
    <img alt="Crafted in Egypt · bassel1000.github.io" src="./.github/assets/footer-dark.svg" width="100%" />
  </picture>
</a>

</div>
