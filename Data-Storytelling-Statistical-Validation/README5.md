# E-Commerce Data Storytelling & Statistical Validation

## Apex Internship - Task 4

### Project Overview

This project focuses on transforming raw e-commerce sales data into meaningful business insights through data analysis, visualization, storytelling, and statistical validation. The objective is to help stakeholders make informed decisions by identifying sales trends, customer behavior patterns, and regional performance differences.

---

## Objectives

* Analyze e-commerce sales data.
* Identify key business trends and patterns.
* Create visualizations for decision-making.
* Develop a business-focused data story.
* Perform statistical hypothesis testing.
* Provide actionable business recommendations.

---

## Dataset Information

The dataset contains e-commerce transaction records from 2024–2025, including:

* Order Details
* Product Categories
* Sales Amount
* Profit
* Quantity
* Customer Information
* Regions
* Payment Methods

### Dataset Size

* Records: 5,000+
* Multiple Product Categories
* Four Sales Regions
* Multiple Payment Methods

---

## Data Cleaning Process

The following preprocessing steps were performed:

* Removed duplicate records
* Handled missing values
* Verified data consistency
* Checked data types
* Prepared data for analysis

---

## Exploratory Data Analysis

### Regional Performance Analysis

* North region generated the highest sales.
* South region generated the lowest sales.
* East and West regions showed stable performance.

### Category Analysis

Top-performing categories included:

* Home Decor
* Furniture
* Clothing
* Books

### Payment Method Analysis

Customers used a variety of payment options:

* UPI
* Credit Card
* Debit Card
* Cash on Delivery
* Net Banking

---

## Key Business Insights

### Insight 1

The North region consistently outperformed other regions in terms of sales revenue.

### Insight 2

Home Decor emerged as the highest revenue-generating product category.

### Insight 3

Customer payment preferences were diversified, highlighting the importance of supporting multiple payment methods.

### Insight 4

Higher sales generally resulted in increased profits, although profitability varied by category.

---

## Statistical Validation

### Business Question

Does the North region generate significantly different sales compared to the South region?

### Null Hypothesis (H₀)

There is no significant difference in average sales between North and South regions.

### Alternative Hypothesis (H₁)

There is a significant difference in average sales between North and South regions.

### Statistical Test Used

Independent Samples T-Test

### Results

| Metric      | Value  |
| ----------- | ------ |
| T-Statistic | 2.946  |
| P-Value     | 0.0032 |
| Alpha       | 0.05   |

### Conclusion

Since the p-value is less than 0.05, the null hypothesis is rejected. The analysis indicates a statistically significant difference between North and South regional sales performance.

---

## Business Recommendations

* Increase marketing efforts in the South region.
* Focus on high-performing product categories.
* Expand successful strategies from the North region.
* Maintain multiple payment options.
* Prioritize products with strong profit margins.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook
* GitHub

---

## Repository Structure

```text
Ecommerce-Data-Storytelling-Statistical-Validation

├── cleaned_Ecommerce_Sales_Data_2024_2025.csv
├── task4_analysis.ipynb
├── Data_Storytelling_Presentation.pptx
├── hypothesis_testing_summary.pdf
├── README.md
└── images/
```

---

## Project Outcome

This project successfully combined data analytics, business storytelling, and statistical validation to derive meaningful insights from e-commerce sales data. The findings support data-driven decision-making and provide actionable recommendations for business growth.

---

### Author

**Bogili Leela Prasad**

Apex Internship – Task 4

Data Storytelling & Statistical Validation
