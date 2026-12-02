# HR Attrition Analysis for Adecco India (Excel Project)

This project is part of my Jobaaj Data Analytics course (case study DACS12). I used Excel to study why employees are leaving Adecco India and what the HR team can do about it.

![Dashboard](adecco_hr_dashboard.png)

## About the project

Adecco India is a medium sized software company. Over the last few months it has been losing a lot of employees, and most of them are junior staff in the Sales department. Every time someone leaves, the company has to spend money and time on hiring and training a replacement, and the team's work also suffers.

My job as the analyst was to go through the HR data, find out which groups of employees are leaving the most, see what factors are connected to it, and suggest what management can do to keep people longer.

## Requirements

The case study asked me to clean the data first and check it for missing values, duplicates and anything unusual. After that I had to calculate the main HR metrics (attrition rate, job satisfaction, engagement, performance rating and tenure) and answer 10 basic and 10 medium level questions. Each question came with a hint about which Excel method to use, like COUNTIF, PivotTables with calculated fields, scatter plots with trendlines, CORREL or a t test. The last part was to build a dashboard and give recommendations that HR and senior management could actually act on.

## Dataset

I used the [HR Analytics Case Study dataset from Kaggle](https://www.kaggle.com/datasets/bhanupratapbiswas/hr-analytics-case-study), which is based on the IBM HR attrition data. It has 1,470 employees and 35 columns, including age, department, job role, job level, monthly income, overtime, satisfaction scores, years at the company and whether the employee left.

## Tools and technologies

I did everything in Microsoft Excel. I used Power Query to bring the CSV file into the workbook and set the right data type for each column, and then turned the clean data into an Excel Table so all my formulas could use structured references.

The main formulas I used were COUNTIF, COUNTIFS, AVERAGEIF, AVERAGEIFS, FILTER, CORREL, RSQ, T.TEST, NORM.S.DIST, INDEX and MATCH, VLOOKUP, QUARTILE and GETPIVOTDATA. For grouping I used PivotTables with a calculated field for attrition rate. The charts are a mix of column, bar and line charts, plus scatter plots with trendlines for the relationship questions.

## Process

**Step 1: Understanding the problem.** I first read the case study and listed what management actually wanted to know. The main question was simple: who is leaving and why.

**Step 2: Loading the data.** I imported the CSV with Power Query and kept the raw data in its own sheet without touching it. All the work happens on a separate Clean sheet.

**Step 3: Cleaning and checking.** The data turned out to be quite clean. There were no blank cells and no duplicate employee numbers, and all the scores were inside their expected ranges. Three columns (EmployeeCount, Over18 and StandardHours) had the same value for everyone, so I hid them because they add nothing to the analysis. I found 114 salary outliers using the IQR method, but these are real salaries of senior staff, so I kept them and just flagged them. I also flagged 197 rows where NumCompaniesWorked is 0 even though the person has more experience than their years at Adecco. I left those values as they are because I could not be sure they were wrong. All of these checks are listed in a small block on the Clean sheet.

**Step 4: Adding helper columns.** To make the analysis easier I added a 1 or 0 attrition flag, text labels for the coded scores (for example 1 = Low, 4 = Very High), and groups for age, tenure, income and job level.

**Step 5: Answering the questions.** I answered the 20 questions on two sheets, Easy and Medium, and wrote each question above its answer. I followed the method in each hint, so attrition by department, marital status and so on comes from PivotTables, and relationships like age and job satisfaction are shown with scatter plots and trendlines. For the gender question I also ran a t test to check whether the difference was real or just chance.

**Step 6: Building the dashboard.** The dashboard has eight KPI cards on top, six charts below them, and a short section with the focus area, key takeaways, recommendations and the top factors linked to attrition. In every chart I kept the bars grey and coloured only the highest one red, so it is easy to see where the problem is. I picked red because it is also Adecco's brand colour.

## Insights

1. The overall attrition rate is **16.1%**, which means 237 out of 1,470 employees have left. That is about 1 in every 6 people.
2. Sales has the highest attrition of all departments at 20.6%. Inside Sales, junior employees at Job Level 1 are leaving at **42.1%**, about 2.6 times the company average. This matches exactly what management was worried about.
3. Employees who work overtime leave at 30.5%, compared to only 10.4% for those who don't. That is almost three times higher.
4. Single employees (25.5%) and people with no stock options (24.4%) leave a lot more than everyone else.
5. Employees who left were earning about 30% less per month than those who stayed, and the first two years at the company are the riskiest time, with almost 30% of those people leaving.
6. Using CORREL, the three factors most connected to attrition are overtime, total working years and job level. All the correlations are weak though, so they show a link and not a direct cause.
7. Job satisfaction and performance ratings are almost the same in every group, so on their own they don't explain who leaves.

I also checked gender. Men leave slightly more than women (17.0% compared to 14.8%), but the t test showed the difference is not significant.

## Recommendations

For Adecco India, I would start with junior Sales staff, because that is where most of the problem is. Giving new Sales employees a mentor and a clear path to promotion could make a big difference. Overtime should come down too, starting with the Sales team, since it is the strongest single factor linked to people leaving.

The company should also look at pay and stock options for junior employees together. People at Job Level 1 who left were earning noticeably less, and people without stock options are much more likely to leave. Finally, better onboarding and regular check ins during the first two years would help, because that is when most people quit.

If I wanted to take this analysis further, I would want data over time instead of a single snapshot, so I could see whether attrition goes down after changes are made. Exit interview data would also help, since it would show the actual reasons people give for leaving. Later on, a simple logistic regression model in Python could help spot employees who might leave before they actually resign.

## What I learned

This project helped me get much more comfortable with GETPIVOTDATA and T.TEST, and with linking my answers to PivotTables so they update on their own. I expected job satisfaction to be one of the biggest reasons people leave, but the data showed it was almost the same for everyone, which surprised me. It taught me to check my assumptions against the data before writing conclusions.

The trickiest part was deciding what to do with the 197 rows that didn't add up. In the end I decided to flag them instead of changing or deleting them, because removing data I wasn't sure about felt riskier than keeping it.

## Workbook guide

The file opens on the **dashboard** sheet. The Clean sheet has the cleaned data, helper columns and data quality checks, and Summary Tables has all the PivotTables used in the answers. The 20 questions are answered on the Easy and Medium sheets, and Chart Data holds the small tables that feed the dashboard charts. The raw data sheet is hidden but still inside the file.

## How to open

Download `Adecco_HR_Analysis.xlsx` and open it in Excel 365 or Excel 2021. Some formulas use the FILTER function, which older versions of Excel don't support.

## Author

**Manisha Mali**
LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)

Thanks for reading! I am happy to hear any feedback.
