# HR Attrition Analysis for Adecco India (Excel Project)

This project is part of my Jobaaj Data Analytics course (case study DACS12). I used Excel to study why employees are leaving Adecco India and what the HR team can do about it.

![Dashboard](images/adecco_hr_dashboard.png)

## About the project

Adecco India is a medium sized software company. Over the last few months it has been losing a lot of employees, and most of them are junior staff in the Sales department. Every time someone leaves, the company has to spend money and time on hiring and training a replacement, and the team's work also suffers.

My job as the analyst was to go through the HR data, find out which groups of employees are leaving the most, see what factors are connected to it, and suggest what management can do to keep people longer.

## Requirements

The case study asked for the following:

1. Clean the HR data and check it for missing values, duplicates and anything unusual.
2. Calculate the main HR metrics: attrition rate, job satisfaction score, engagement score, average performance rating and average tenure.
3. Answer 10 basic and 10 medium level questions using specific Excel methods given in the hints, such as COUNTIF, AVERAGE, PivotTables with calculated fields, scatter plots with trendlines, CORREL and a t test.
4. Build a dashboard that shows the results clearly.
5. Share findings and recommendations that senior management and HR can act on.

## Dataset

I used the [HR Analytics Case Study dataset from Kaggle](https://www.kaggle.com/datasets/bhanupratapbiswas/hr-analytics-case-study), which is based on the IBM HR attrition data. It has 1,470 employees and 35 columns, including age, department, job role, job level, monthly income, overtime, satisfaction scores, years at the company and whether the employee left.

## Tools and technologies

Everything in this project was done in Microsoft Excel.

1. **Power Query** to load the raw CSV into the workbook and set the correct data type for each column.
2. **Excel Tables** so formulas use structured references and update on their own.
3. **Formulas:** COUNTIF, COUNTIFS, AVERAGEIF, AVERAGEIFS, FILTER, CORREL, RSQ, T.TEST, NORM.S.DIST, INDEX and MATCH, VLOOKUP, QUARTILE and GETPIVOTDATA.
4. **PivotTables** with a calculated field for attrition rate.
5. **Charts:** column and bar charts, a line chart, and scatter plots with trendlines.
6. **Custom number formats** for the dashboard cards, like "7.0 yrs".

## Process

**Step 1: Understanding the problem.** I first read the case study and listed what management actually wanted to know. The main question was simple: who is leaving and why.

**Step 2: Loading the data.** I imported the CSV with Power Query and kept the raw data in its own sheet without touching it. All the work happens on a separate Clean sheet.

**Step 3: Cleaning and checking.** The data turned out to be quite clean. There were no blank cells and no duplicate employee numbers, and all the scores were inside their expected ranges. Three columns (EmployeeCount, Over18 and StandardHours) had the same value for everyone, so I hid them because they add nothing to the analysis. I found 114 salary outliers using the IQR method, but these are real salaries of senior staff, so I kept them and just flagged them. I also flagged 197 rows where NumCompaniesWorked is 0 even though the person has more experience than their years at Adecco. I left those values as they are because I could not be sure they were wrong. All of these checks are listed in a small block on the Clean sheet.

**Step 4: Adding helper columns.** To make the analysis easier I added a 1 or 0 attrition flag, text labels for the coded scores (for example 1 = Low, 4 = Very High), and groups for age, tenure, income and job level.

**Step 5: Answering the questions.** I answered the 20 questions on two sheets, Easy and Medium, and wrote each question above its answer. I followed the method in each hint, so attrition by department, marital status and so on comes from PivotTables, and relationships like age and job satisfaction are shown with scatter plots and trendlines. For the gender question I also ran a t test to check whether the difference was real or just chance.

**Step 6: Building the dashboard.** The dashboard has eight KPI cards on top, six charts below them, and a short section with the focus area, key takeaways, recommendations and the top factors linked to attrition. In every chart I kept the bars grey and coloured only the highest one red, so it is easy to see where the problem is. I picked red because it is also Adecco's brand colour.

## Insights

1. The overall attrition rate is **16.1%**, which means 237 out of 1,470 employees have left. That is about 1 in every 6 people.
2. **Sales** has the highest attrition of all departments at 20.6%. Inside Sales, junior employees at Job Level 1 are leaving at **42.1%**, which is about 2.6 times the company average. This matches what management was worried about.
3. Employees who work **overtime** leave at 30.5%, compared to only 10.4% for those who don't. That is almost three times higher.
4. **Single** employees leave at 25.5%, around double the rate of married or divorced employees.
5. People with **no stock options** leave at 24.4%, while people with any stock options leave at only 9.9%.
6. Employees who left were earning about **30% less** per month than those who stayed.
7. The **first two years** are the riskiest time. Almost 30% of people with 2 years or less at the company have left.
8. Using CORREL, the three factors most connected to attrition are overtime, total working years and job level. All the correlations are weak though, so they show a link and not a direct cause.
9. Men leave slightly more than women (17.0% compared to 14.8%), but the t test shows this difference is not significant.
10. Job satisfaction and performance ratings are almost the same in every group, so on their own they don't explain who leaves.

## Recommendations

**For Adecco India**

1. Focus on junior Sales staff first. Giving new Sales employees a mentor and a clear path to promotion could make a big difference, since this is the group with the highest attrition.
2. Reduce regular overtime, starting with the Sales team, because overtime is the strongest single factor linked to people leaving.
3. Offer stock options to junior employees as well. Right now people without stock options are much more likely to leave.
4. Review the pay at Job Level 1, since the people who left were earning noticeably less.
5. Improve onboarding and have regular check ins with new joiners during their first two years.

**For improving this analysis**

1. The data is a single snapshot, so I could not see how attrition changes over time. Monthly or yearly data would help track whether things get better after changes are made.
2. Exit interview data would explain the actual reasons people give for leaving, which the numbers alone can't show.
3. A simple predictive model, like logistic regression in Python, could help find employees who are at risk of leaving before they actually resign.

## Workbook guide

1. **dashboard:** the one page summary shown above.
2. **Clean:** cleaned data, helper columns and the data quality checks.
3. **Summary Tables:** the PivotTables used in the answers.
4. **Easy:** answers to the 10 basic questions.
5. **Medium:** answers to the 10 medium questions.
6. **Chart Data:** small tables that feed the dashboard charts.

The raw data sheet is hidden but still inside the file.

## How to open

Download `Adecco_HR_Analysis.xlsx` and open it in Excel 365 or Excel 2021. Some formulas use the FILTER function, which older versions of Excel don't support.

## Author

**Manisha Mali**
LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)

Thanks for reading! I am happy to hear any feedback.
