# Excel-Data-Analysis-Practice
Created and analyzed a mobile phone sales dataset in Excel to improve my data analysis skills.
# Mobile Store Sales Analysis using Excel

## Overview

This project is a beginner-level Excel data analysis project based on a mobile phone store dataset.

The dataset contains information about:

* Product ID
* Phone Name
* Brand
* Price
* Quantity Sold
* City
* Sales Person
* Total Sales Amount

The goal of this project was to practice Excel formulas and learn how to analyze business data.

---

## Excel Skills Used

* SUM
* AVERAGE
* MAX / MIN
* COUNTIF
* SUMIF
* AVERAGEIF
* IF
* COUNTA
* UNIQUE
* Basic Pivot Table concepts

---

## Analysis Performed

* Calculated total quantity sold
* Calculated total sales amount
* Found the brand with the highest sales
* Found the city with the highest quantity sold
* Found the top-performing salesperson
* Compared sales between different brands
* Calculated average price and average sales amount
* Counted unique brands and phones

---

## Key Insights

* Apple generated the highest total sales revenue.
* Hyderabad had the highest number of phones sold.
* Suresh was the top salesperson.
* Samsung sold many units, but Apple generated more revenue because of its higher-priced phones.
* Redmi had the lowest sales revenue.

---

## Dataset Columns

| Column Name        | Description                   |
| ------------------ | ----------------------------- |
| Product ID         | Unique ID for each phone      |
| Phone Name         | Name of the phone             |
| Brand              | Phone brand                   |
| Price              | Price of the phone            |
| Quantity Sold      | Number of units sold          |
| City               | City where the phone was sold |
| Sales Person       | Employee who sold the phone   |
| Total Sales Amount | Price × Quantity Sold         |

---

## Sample Formula Used

```excel
=SUMIF(C2:C16,"Apple",H2:H16)
```

This formula calculates the total sales amount for Apple phones.

```excel
=IF(E2>=5,"High Sale","Low Sale")
```

This formula categorizes sales based on quantity sold.

---

## Future Improvements

* Create Pivot Tables
* Build charts and dashboards
* Add payment method and profit columns
* Perform city-wise and brand-wise comparisons

---

## Tools Used

* Microsoft Excel
* GitHub

This project is part of my journey in data analysis
