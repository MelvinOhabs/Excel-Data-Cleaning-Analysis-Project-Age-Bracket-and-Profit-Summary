# Excel-Data-Cleaning-Analysis-Project-Age-Bracket-and-Profit-Summary

Project Overview

This project focuses on data cleaning, transformation, and analysis using Microsoft Excel.
The goal was to extract meaningful insights from a raw dataset by performing cleaning, standardization, calculation, and segmentation tasks — showcasing core Excel analytics skills.

🎯 Objectives

Clean the dataset where necessary.

Calculate Total Revenue, Total Cost, and Total Profit.

Fill incomplete or abbreviated words in Column F with their full forms.

Generate an Age Bracket column using conditional logic:

Age > 50 → “Old”

Age ≥ 30 → “Middle Age”

Age < 30 → “Adolescent”

Create a summary table showing the count of each age group.

🧱 Steps and Approach

🧹 1. Data Cleaning

Removed duplicate or inconsistent entries.

Standardized formats (text casing, numeric values).

Checked for missing data and filled where necessary.

💰 2. Revenue, Cost & Profit Calculation

Used Excel formulas to compute total metrics:

=SUM(Revenue)

=SUM(Cost)

=SUM(Profit)


Verified profit values for accuracy.

🧾 3. Data Standardization

Expanded shortened or approximate words to their correct full forms in Column F for clarity.

👥 4. Age Bracket Categorization

Used a nested IF formula to classify customers by age:

=IF(Age>50,"Old",IF(Age>=30,"Middle Age","Adolescent"))

📈 5. Age Bracket Summary

Created a summary count using COUNTIF or a Pivot Table.

Age Bracket	Count

Old People	283

Middle Age	658

Adolescent	85

💡 Key Insights

Most customers fall within the Middle Age (30–50) range.

Old customers (50+) represent a smaller group but may indicate a loyal or higher-value segment.

Cleaned and categorized data enables faster, more structured reporting and decision-making.

🧰 Tools Used

Tool	Purpose
Microsoft Excel	Data cleaning, analysis, and visualization

Excel Formulas	IF, SUM, COUNTIF

Pivot Tables	Generating summaries

Conditional Formatting	Highlighting patterns and anomalies

🧠 Lessons Learned

Systematic cleaning improves data integrity and analysis accuracy.

Logical formulas make Excel a powerful data analytics tool.

Even simple datasets can uncover meaningful patterns when properly organized.

🌟 Next Steps

Visualize the age group distribution with bar or pie charts.

Analyze revenue and profit contribution by age bracket.
