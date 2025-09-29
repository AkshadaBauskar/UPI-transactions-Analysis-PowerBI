# UPI Transactions Dashboard (Datasource: Excel → Power BI)

### Dashboard Link : https://app.powerbi.com/reportEmbed?reportId=3f44a2b2-4a10-426b-a03a-845d7f0ca6d3&autoAuth=true&ctid=4190cc35-fd93-4aa6-9817-c1121132f7e2

## Problem Statement

This dashboard provides an analysis of UPI transactions, helping stakeholders track volumes, balances, customer demographics, and payment behaviors for 2024. Users can explore transaction trends by month, city, bank, device, gender, and payment method, with slicers and bookmarks enabling interactive exploration.

The solution integrates Excel data with Power Query for cleaning, calculated columns for segmentation, and Power BI visuals such as line charts, matrices, and bookmarks for professional reporting.

Overall, the dashboard enables financial institutions and payment platforms to identify key usage patterns, monitor performance, and design strategies to enhance adoption, customer experience, and profitability.

### Steps followed 

- Step 1 Data Acquisition and Preparation:

The project began with the creation of a blank report in Power BI Desktop. The UPI transactions dataset, stored in an Excel workbook, was imported from Sheet1. In Power Query Editor, the data was reviewed and cleaned by renaming the query to “UPI transactions,” splitting the transaction time column to retain only time, and converting customer and merchant account numbers into text to prevent formatting issues. Data types for all columns were validated and corrected to ensure accurate modeling.
- Step 2 Data Profiling and Quality Assessment:

The dataset of 20,000 records was loaded in full, and profiling was performed across the entire dataset. Column distribution, quality, and profiling were enabled. Each column was checked for nulls, distinct values, min/max ranges, and errors. Since the dataset had no nulls or errors, it was confirmed to be clean and ready for reporting.
- Step 3 Report Formatting and Layout:
The report canvas was configured with a professional 16:9 aspect ratio, background color, wallpaper, and transparency settings. Layout design focused on evenly fitting five slicers per row by calculating exact sizes, margins, and spacing. Alignment guides were used for consistency. Multiple rows of slicers were created to allow extensive filtering.

- Step 4 Data Modeling and Slicer Enhancements:
A calculated column age groups was created using DAX with nested IF functions, segmenting customers into A1 (≤25), A2 (≤35), and A3 (>35). Duplicate slicers were replaced with diverse filters including bank sent/received, city, device, gender, age groups, merchant, payment method, purpose, and transaction type. To support navigation, the report page was duplicated to ensure consistent slicer structure across multiple pages.
```DAX
Age Group = IF('UPI Transactions'[CustomerAge] <= 25, "A1", 
            IF('UPI Transactions'[CustomerAge] <= 35, "A2", "A3"))
```
![Step 4](./images/step3.png)
- Step5 Visualization Development:
A line chart was added to display transaction amounts by month for 2024, with smoothing, formatting, and clear labeling. On the second page, a matrix visual was created to show transaction amounts and remaining balances by month, with city and currency as hierarchical drill-down columns. Formatting improvements included number formats, subtotals, fonts, borders, and gridlines. Report-level filters were applied to currency for consistency across visuals.
- Step 6 Interactivity Features:
Slicers were synced across pages to ensure filter selections applied consistently throughout the report. Conditional formatting was applied to the matrix to visually differentiate transaction volumes with color gradients. These improvements enhanced readability and user interaction.
- Step 7 Advanced Visual Controls Using Bookmarks:
Bookmarks were used to create interactive toggling between overlapping visuals (line and column charts) on the same canvas for both transaction amounts and balances. Bookmark navigator buttons were added and formatted, enabling smooth switching between chart types. States were tested to ensure proper control of slicers and data representation.
- Step 8  Publishing and Next Steps:
The report was finalized with a multi-page layout, interactive slicers, and bookmark navigation and published to PowerBI service. The project demonstrated strong practices in cleaning, profiling, modeling, and visualization.
![Step 8](./images/step8.png)

# Snapshot of Dashboard (Power BI Service)

 
![Dashboard Page 1](./images/Dashboard_page_1.png)

![Dashboard Page 2](./images/Dashboard_page_1_balance_line.png)

![Dashboard Page 2](./images/Dashboard_page_1_line.png)

![Dashboard Page 2](./images/Dashboard_page_2.png)

![Dashboard Page 2](./images/Dashboard_transaction_column.png)

## Insights  

A multi-page report was created in Power BI Desktop and published to Power BI Service. The dashboard highlights balances, transactions, and city-level details, providing comprehensive visibility into UPI activity across 2024.

**1. Balance Analysis by Month**

The column chart of **Balance by Month (2024)** showed balances ranging between **8.2M and 8.5M** across all months, with June peaking at **8.5M**. This indicates consistent monthly balances with only slight fluctuations, reflecting stable UPI fund flows throughout the year.

**2. Balance Trends by City and Merchant**

The line chart analysis filtered for **Mumbai and Amazon transactions** revealed a steady increase in balances from **1.56M in January to 1.67M by September**. This demonstrates growing adoption of UPI for e-commerce transactions in metropolitan regions.

**3. Transaction Patterns by Month**

The line chart for Transactions by Month (2024) highlighted cyclical peaks and troughs. Transactions peaked at **1.71M in May** and again at **1.69M in October**, while July and August showed the lowest volumes (around 1.60M). This seasonal variation suggests consumer spending is higher during mid-year and festive periods.

**4. City-Level Transaction Insights**

The matrix visual on Page 2 detailed balances across cities and currencies. For example:

- Mumbai (INR) reported monthly amounts around **1.67M–1.70M**, maintaining a strong balance base.

- Delhi (USD equivalent) peaked in February with **1.69M*, suggesting high transaction volumes early in the year.

- Bangalore (EUR equivalent) and Hyderabad (GBP equivalent) showed relatively smaller contributions compared to Mumbai and Delhi, but balances remained consistent month-to-month.

**5. Transaction Volume Consistency**

The **column chart for Transactions by Month (2024)** confirmed relatively stable transaction counts between **1.6M and 1.7M** per month. The peaks in February and May highlighted strong consumer adoption periods, while July and August reflected seasonal slowdowns.

The UPI dashboard shows that while balances remained stable throughout 2024, transaction volumes experienced seasonal spikes, particularly during mid-year and festive periods. Mumbai and Delhi dominated UPI activity, with consistent high balances, while e-commerce (Amazon) transactions steadily increased, highlighting digital payment growth in urban centers.
