# 📊 Employee Performance Analysis

An Excel-based Data Analytics project that examines employee
distribution, salary patterns, work experience, and performance ratings
across departments and cities. The project uses **Microsoft Excel** for data
cleaning, formula-based data imputation, descriptive statistics, Pivot
Tables, Pivot Charts, and an Interactive Dashboard.

---

## 📑 Table of Contents

-   [Project Overview](#-project-overview)
-   [Objectives](#-objectives)
-   [Repository Structure](#-repository-structure)
-   [Data Sources](#-data-sources)
-   [Data Cleaning](#-data-cleaning)
-   [Data Transformation](#-data-transformation)
-   [Exploratory Data Analysis](#-exploratory-data-analysis)
-   [Dashboard Insights](#-dashboard-insights)
-   [Types of Analytics](#-types-of-analytics)
-   [Recommendations](#-recommendations)
-   [Project Screenshots](#-project-screenshots)
-   [Conclusion](#-conclusion)
-   [Tools & Technologies](#-tools--technologies)
-   [Key Learnings](#-key-learnings)
-   [Author](#-author)
-   [Acknowledgement](#-acknowledgement)

---

## 📌 Project Overview

The **Employee Performance Analysis** project focuses on analyzing
employee data to understand workforce composition, salary distribution,
performance ratings, experience levels, and differences across
departments and cities.

The analysis uses a dataset containing **15 employee records and 9
attributes**. It covers four departments---Finance, HR, IT, and
Sales---and three cities---Bangalore, Chennai, and Hyderabad.

**Microsoft Excel** was used to organize and clean the dataset, apply
formulas for missing-value imputation, summarize information using Pivot
Tables, calculate descriptive statistics, and develop charts and an
interactive dashboard. The results provide a descriptive view of
employee-related patterns that may support further HR planning and
investigation.

---

## 🎯 Objectives

-   Analyze employee distribution across departments and cities.
-   Review average salary and performance ratings by department.
-   Compare average performance ratings across gender groups.
-   Explore the relationship between employee experience and performance.
-   Calculate descriptive statistics to understand salary distribution.
-   Present findings through Excel summaries, charts, and an interactive dashboard.

---

## 📁 Repository Structure

``` text
Excel_Employee_Performance_Analysis/
│
├── 📑 EPA_Analysis_Report/
│   └── 📕 Employee_Performance_Analysis_Project_Report.pdf
│
├── 🖼️ EPA_Images/
│   │
│   ├── 🧹 EPA_Imputation_Images/
│   │   ├── 🖼️ EPA_Cleaned_Dataset.png
│   │   └── 🖼️ EPA_Data_Imputation.png
│   │
│   └── 📊 EPA_PivotTable_Images/
│       ├── 🖼️ Descriptive_Statistics.png
│       ├── 🖼️ KPI's.png
│       ├── 🖼️ PivotTable_1.png
│       ├── 🖼️ PivotTable_2.png
│       ├── 🖼️ PivotTable_3.png
│       ├── 🖼️ PivotTable_4.png
│       ├── 🖼️ PivotTable_5.png
│       └── 🖼️ PivotTable_6.png
│
├── 📈 EPA_Project/
│   └── 📗 Employee_Performance_Analysis_Dashboard_V4.xlsx
│
├── 📂 EPA_Raw_Dataset/
│   └── 📗 EPA_Raw_Dataset.xlsx
│
├── 🖼️ EPA_Dashboard_Image.png
│
└── 📄 README.md
```

---

## 📂 Data Sources

-   **Source dataset:** `EPA_Raw_Dataset.xlsx`
-   **Cleaned dataset:** `EPA_Cleaned_Data` worksheet in `Employee_Performance_Analysis_Dashboard_V4.xlsx`
-   **Data volume:** 15 employee records and 9 attributes.
-   **Geographic coverage:** Bangalore, Chennai, and Hyderabad.

### Dataset Attributes

  -----------------------------------------------------------------------
  Attribute               Data Type               Description
  ----------------------- ----------------------- -----------------------
  Employee_ID             Text                    Unique employee
                                                  identifier

  Name                    Text                    Employee name

  Gender                  Categorical             Gender category
                                                  recorded in the dataset

  Department              Categorical             Employee department:
                                                  IT, HR, Finance, or
                                                  Sales

  Age                     Numeric                 Employee age in years

  Salary                  Numeric                 Employee salary in INR

  Experience_Years        Numeric                 Years of work
                                                  experience

  City                    Categorical             City associated with
                                                  the employee record

  Performance_Rating      Numeric                 Employee performance
                                                  rating as represented
                                                  in the dataset
  -----------------------------------------------------------------------

## 🧹 Data Cleaning

The raw employee dataset was reviewed and prepared for analysis. The
workbook contains a cleaned-data worksheet named `EPA_Cleaned_Data` and
a separate `EPA-Data_Imputation` worksheet with formula-based handling
for missing values.

### Data Imputation

Missing values were handled using predefined replacement values or
average-based imputation, depending on the attribute.

  -----------------------------------------------------------------------
  Attribute                           Imputation Approach
  ----------------------------------- -----------------------------------
  Name                                Replaced a missing name with
                                      `Mani`.

  Department                          Replaced a missing department with
                                      `IT`.

  Age                                 Replaced a missing age with the
                                      overall average age, rounded to a
                                      whole number.

  Salary                              Replaced a missing salary with the
                                      average salary for the
                                      corresponding department.

  Experience_Years                    Replaced missing experience with
                                      the department-wise average,
                                      rounded to a whole number.

  City                                Replaced a missing city with
                                      `Chennai`.

  Performance_Rating                  Replaced a missing rating with the
                                      overall average rating, rounded to
                                      a whole number.
  -----------------------------------------------------------------------

### Excel Functions Used in Data Imputation

  -----------------------------------------------------------------------
  Excel Function                      Simple Description
  ----------------------------------- -----------------------------------
  `IF()`                              Checks a condition and returns one
                                      value if TRUE and another value if
                                      FALSE.

  `ISBLANK()`                         Checks whether a referenced cell is
                                      empty.

  `AVERAGE()`                         Calculates the arithmetic mean of a
                                      range of numerical values.

  `AVERAGEIF()`                       Calculates the average of values
                                      that meet a specified condition,
                                      such as a department.

  `ROUND()`                           Rounds a number to a specified
                                      number of digits.
  -----------------------------------------------------------------------

`IF()` and `ISBLANK()` identify missing values. `AVERAGE()` and
`AVERAGEIF()` calculate replacement values, while `ROUND()` rounds
selected imputed values to whole numbers.

---

## 🔄 Data Transformation

After data cleaning and imputation, the prepared employee data was
organized for analysis and dashboard reporting.

-   Prepared cleaned fields for analysis, including cleaned name, department, age, salary, experience, city, and performance rating.
-   Summarized employee counts by department and city.
-   Calculated average salary by department.
-   Compared average performance ratings by gender, department, and city.
-   Prepared data summaries for the experience-versus-performance analysis.
-   Organized KPI values and chart summaries for the dashboard.

---

## 🔎 Exploratory Data Analysis

Descriptive statistics were calculated to understand the salary
distribution across the 15 employee records.

### Key Performance Indicators

  KPI                                Result
  ---------------------------- ------------
  Total Employees                        15
  Average Age                      28 years
  Average Performance Rating           3.87
  Average Experience             4.60 years
  Average Salary                 ₹48,193.33

### Salary Descriptive Statistics

  Statistic                      Value
  -------------------- ---------------
  Mean                      ₹48,193.33
  Standard Error              2,240.50
  Median                       ₹46,200
  Mode                         ₹45,000
  Standard Deviation          8,677.43
  Sample Variance        75,297,809.52
  Kurtosis                     -0.2196
  Skewness                      0.6849
  Range                        ₹29,000
  Minimum                      ₹36,000
  Maximum                      ₹65,000
  Sum                         ₹722,900
  Count                             15

**Interpretation:** The average salary is ₹48,193.33, while the median
salary is ₹46,200. Salaries range from ₹36,000 to ₹65,000. The standard
deviation of ₹8,677.43 indicates variation in salaries. The positive
skewness of approximately 0.68 indicates a moderately longer upper tail,
with some higher salaries influencing the mean.

---

## 📊 Dashboard Insights

The interactive Excel dashboard contains five KPI cards and six
visualizations. Three slicers---**Gender, Department, and City**---allow
users to filter the dashboard and explore different employee groups.

### Key Findings

  -----------------------------------------------------------------------
  Analysis Area                       Key Insight
  ----------------------------------- -----------------------------------
  Employee Distribution by Department IT has the largest workforce, with
                                      7 employees (46.67%). Finance and
                                      HR have 3 employees each (20%),
                                      while Sales has 2 employees
                                      (13.33%).

  Average Salary by Department        Finance records the highest average
                                      salary at ₹62,500. HR records the
                                      lowest average salary at
                                      approximately ₹39,667.

  Performance Rating by Department &  The dashboard compares average
  City                                performance ratings across
                                      departments and cities. Finance has
                                      the highest department-level
                                      average rating, while the displayed
                                      city-level values vary by
                                      department.

  Gender-wise Performance Rating      The average rating is approximately
                                      3.86 for female employees and 3.88
                                      for male employees, indicating very
                                      similar averages.

  Employee Distribution by City       Chennai has the largest employee
                                      group, with 8 employees (53.33%),
                                      followed by Bangalore with 4
                                      (26.67%) and Hyderabad with 3
                                      (20%).

  Experience vs Performance           The scatter plot provides an
                                      exploratory view of the
                                      relationship between years of
                                      experience and performance ratings.
                                      The plotted trend line indicates a
                                      positive association in this
                                      dataset.
  -----------------------------------------------------------------------

---

## 📈 Types of Analytics

### 1. Descriptive Analytics --- What happened?

**Techniques:** KPI summaries, descriptive statistics, Pivot Tables,
Pivot Charts, and dashboard visualizations.

The project summarizes the 15 employee records to describe workforce
distribution, salary levels, experience, and performance ratings. The
overall average salary is ₹48,193.33, the average performance rating is
3.87, and average experience is 4.6 years.

### 2. Diagnostic Analytics --- Why did it happen?

**Techniques:** Department-wise and city-wise comparisons, gender-based
comparison, salary analysis, and experience-versus-performance
visualization.

The analysis highlights differences across departments and cities.
Finance records the highest average salary and department-level
performance rating in this dataset, while IT has the largest workforce.
These patterns may indicate areas for further investigation, but they do
not establish the causes of the differences. The dataset contains only
15 employees and does not include additional context such as job roles,
training records, responsibilities, or evaluation criteria.

### 3. Predictive Analytics --- What may happen?

**Current Status:** No predictive model or forecasting technique was
developed in this project.

The dashboard presents historical employee data and descriptive
patterns. The experience-versus-performance scatter plot is exploratory
and should not be interpreted as a predictive model. Future predictive
analysis would require a larger dataset with multiple performance-review
periods and relevant employee attributes, followed by model validation.

### 4. Prescriptive Analytics --- What should be considered?

The project uses observed patterns to identify areas that may merit
further HR review. The recommendations below are considerations for
further investigation rather than conclusions about the causes of
employee performance.

---

## 💡 Recommendations

-   **Review Salary Structure:** Examine departmental salary differences
    alongside job roles, responsibilities, experience, and performance
    to support fair compensation practices.
-   **Enhance Employee Development:** Investigate development and
    performance-support opportunities in departments with comparatively
    lower average ratings, particularly IT.
-   **Evaluate Experience and Performance:** Study the relationship
    between experience and performance alongside other relevant factors
    to identify potential mentoring or training needs.
-   **Monitor Departmental Performance:** Track performance consistently
    across departments and locations to identify changes and support
    workforce planning.
-   **Strengthen Future HR Analytics:** Include additional information
    such as job roles, training participation, tenure, and historical
    performance ratings in future analysis.

---

## 📷 Project Screenshots

### Employee Performance Analysis Dashboard

![Employee Performance Analysis Dashboard](EPA_Dashboard_Image.png)

### Data Imputation Worksheet

![Employee Performance Analysis - Data Imputation](EPA_Images/EPA_Imputation_Images/EPA_Data_Imputation.png)

### Salary Descriptive Statistics

![Salary Descriptive Statistics](EPA_Images/EPA_PivotTable_Images/Descriptive_Statistics.png)

---

## 📝 Conclusion

The Employee Performance Analysis project summarizes workforce
distribution, salaries, experience, and performance ratings across 15
employee records. IT represents the largest department, and Chennai has
the largest city-based employee group. Finance records the highest
average salary and department-level performance rating in this dataset.
Gender-based average performance ratings are similar, while the
experience-versus-performance chart provides an exploratory view of a
possible positive association.

The Excel dashboard brings these findings together through KPI cards,
charts, and interactive slicers. Since the dataset is small, the results
are descriptive and should be treated as a starting point for further
investigation rather than definitive evidence about employee
performance.

---

## 🛠️ Tools & Technologies

-   **Microsoft Excel**
-   Excel formulas and functions
-   Data cleaning and Imputation
-   Descriptive Statistics
-   Pivot Tables & Pivot Charts
-   Data visualization

---

## 📚 Key Learnings

-   Preparing and organizing a structured employee dataset.
-   Handling missing values using Excel formulas.
-   Applying `IF()`, `ISBLANK()`, `AVERAGE()`, `AVERAGEIF()`, and `ROUND()`.
-   Calculating and interpreting descriptive statistics.
-   Creating Pivot Tables and Pivot Charts for data summarization.
-   Building an interactive Excel dashboard using slicers.
-   Comparing workforce and performance patterns across departments, cities, and gender groups.
-   Communicating findings while recognizing the limitations of a small dataset.

---

## 👤 Author

**Manikandan S**

Aspiring Data Analyst | Learning Advanced Excel | SQL | Power BI | Tableau | Python | Data Visualization & Business Insights

-   🔗 LinkedIn: <https://www.linkedin.com/in/manikandan042/>
-   💻 GitHub: <https://github.com/ManikandanSuriyakumar>
-   📧 Email: manisuriyakumar042@gmail.com

---

## 🙏 Acknowledgement

This Project is developed for educational and learning purposes to demonstrates end-to-end data analysis in Excel: data cleaning and transformation, descriptive analysis, formula-based imputation of missing values, and an interactive PivotTable-driven dashboard with KPIs and slicers.

---

⭐ If you found this project helpful, consider giving the repository a star!
