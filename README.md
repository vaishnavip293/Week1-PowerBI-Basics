# Week 1 – Power BI Basics

## Files
- `Week1_Sales_Dataset.xlsx` – sample sales data for importing into Power BI.
- `Week1_Report.docx` – practical report with objectives, steps, formulas and conclusion.
- `DAX_and_Power_Query_Guide.txt` – copy-ready DAX formulas and cleaning notes.

## How to use
1. Open Power BI Desktop.
2. Home > Get Data > Excel workbook.
3. Select `Week1_Sales_Dataset.xlsx` and the `SalesData` sheet.
4. Choose Transform Data to open Power Query.
5. Replace null values in the Region and Product text columns with `Not Available`.
6. Confirm data types and select Close & Apply.
7. Create the `Total` and `Profit` calculated columns using the DAX guide.
8. Create measures for Total Revenue and Total Profit.
9. Build visuals:
   - Card: Total Revenue
   - Clustered bar/column chart: Sales by Region
   - Bar chart: Top 5 Products by Profit (apply Top N = 5 using Profit)

## Important
The Excel file is a practice dataset. A `.pbix` report file is not included because it must be created and saved in Power BI Desktop.
