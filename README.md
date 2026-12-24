# Accenture India – HR Analytics Portal

## 1. Project Overview
This Power BI project analyses workforce, attrition, compensation, performance and promotions. Data shown is as on **30 April 2025**.

## 2. Project Objectives
1. Track headcount and workforce distribution.
2. Measure attrition and retention.
3. Compare salaries across departments, levels and gender.
4. Review performance, promotions and training.
5. Give leaders one summary of HR health.

## ▶ Demo Video

<a href="https://drive.google.com/file/d/14zoGkh3IUvutU65paYF8lUGElSSNXxa5/view?usp=sharing" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/▶-Watch%20Demo%20Video-181717?style=for-the-badge&logo=github&logoColor=white" alt="Watch Demo Video" />
</a>

## 3. Tools Used
| Tool | Use |
|---|---|
| Excel / CSV | Source data |
| Power Query | Data cleaning |
| Power BI Desktop | Data model and visuals |
| DAX | KPIs and dynamic notes |

## 4. Step-by-Step Development

### Step 1: Collect Data
**Objective:** Gather employee ID, department, job level, city, gender, hire date, exit date, salary, rating, promotion and training data.

### Step 2: Clean Data
**Objective:** Make the data reliable. In Power Query, remove duplicate employee records, set data types and standardise department names (for example, “AI & ML” and “HR”). Keep a blank exit date for current employees.

### Step 3: Build the Data Model
**Objective:** Make filters work correctly. Connect the Employee table to Department, City and Date tables. If Date has both hire and exit relationships, keep one active and use `USERELATIONSHIP` for the other.

### Step 4: Create DAX Measures
**Objective:** Calculate KPIs that respond to filters. These assume one row per employee; change names to match your model.

```dax
Total Employees = DISTINCTCOUNT(Employee[EmployeeID])

Total Attrition =
CALCULATE([Total Employees], NOT ISBLANK(Employee[ExitDate]))

Active Employees = [Total Employees] - [Total Attrition]
Attrition Rate = DIVIDE([Total Attrition], [Total Employees])
Retention Rate = 1 - [Attrition Rate]

Average Salary LPA = DIVIDE(AVERAGE(Employee[AnnualSalary]), 100000)
Average Rating = AVERAGE(Employee[PerformanceRating])

Promotion Rate =
DIVIDE(
    CALCULATE([Total Employees], Employee[Promoted] = "Yes"),
    [Total Employees]
)

Training Completion % =
DIVIDE(
    CALCULATE([Total Employees], Employee[TrainingCompleted] = "Yes"),
    [Total Employees]
)
```

These are all-time measures. For yearly trends, define who was employed or left within each period.

### Step 5: Design the Home Page
**Objective:** Provide easy navigation. Add the title, data date and five cards, each with a Page Navigation button.

<img width="1330" height="747" alt="Screenshot 2026-12-24 111336" src="https://github.com/user-attachments/assets/a0113685-5027-433f-8c66-c46d9a809161" /> <br> <br>


### Step 6: Workforce Overview
**Objective:** Understand who works where. Add slicers for Year, Quarter, Job Level, City, Department and Gender, then the KPI cards, map, charts and department table.

<img width="1322" height="750" alt="Screenshot 2026-12-24 111440" src="https://github.com/user-attachments/assets/18cb3458-4af1-43d0-8ea9-29c180280a4c" /> <br> <br>


**Screenshot reading:** 50,000 employees, 16% attrition, 10.26 years average tenure and a 61 : 39 gender ratio (male to female).

**Dynamic note:**
```dax
Workforce Note =
"Employees: " & FORMAT([Total Employees], "#,##0") &
" | Active: " & FORMAT([Active Employees], "#,##0")
```

### Step 7: Attrition & Retention
**Objective:** Find where employees are leaving. Add KPI cards, location and department visuals, a gender donut, trend and detail table.

<img width="1327" height="742" alt="Screenshot 2026-12-24 111459" src="https://github.com/user-attachments/assets/64450492-6372-4650-95ab-3728faf74217" />


**Screenshot reading:** 8,000 exits, 16% attrition and 84% retention. SAP shows the most exits in the bar chart (575).

**Dynamic note:**
```dax
Attrition Note =
"Attrition is " & FORMAT([Attrition Rate], "0.0%") &
" and retention is " & FORMAT([Retention Rate], "0.0%")
```

### Step 8: Compensation Analytics
**Objective:** Compare pay fairly across groups. Add payroll and salary cards, salary bands, department and gender visuals, and a job level table.

<img width="1327" height="737" alt="Screenshot 2026-12-24 111510" src="https://github.com/user-attachments/assets/e8e420c2-e30b-4672-aea6-e6fc3703354b" /> <br> <br>




**Screenshot reading:** Average salary is 31.45 LPA. Median salary is shown as 2.65M, about 26.5 LPA.

**Dynamic note:**
```dax
Salary Note =
"Average salary: " & FORMAT([Average Salary LPA], "0.00") & " LPA"
```

### Step 9: Performance & Promotion
**Objective:** Identify talent and learning progress. Add rating, promotion and training cards, rating distribution, department promotions and a talent table.

<img width="1337" height="745" alt="Screenshot 2026-12-24 111522" src="https://github.com/user-attachments/assets/0cdd2fab-962e-48a3-8e9c-03e70a8d931f" />


**Screenshot reading:** Average rating 3.58, promotion rate 26.81%, 22,659 high performers and 92.01% training completion.

**Dynamic note:**
```dax
Performance Note =
"Rating: " & FORMAT([Average Rating], "0.00") &
" | Promotion: " & FORMAT([Promotion Rate], "0.0%") &
" | Training: " & FORMAT([Training Completion %], "0.0%")
```

Place each note measure in a Card visual. It changes with the slicers.

### Step 10: Executive Summary
**Objective:** Summarise headcount, attrition, salary, rating and promotion on one page, with the main risks and actions. A screenshot of this page was not included.

<img width="1331" height="742" alt="Screenshot 2026-12-24 111713" src="https://github.com/user-attachments/assets/76273c75-73a9-4969-84d9-cfa5914f2bb3" /> <br> <br> 


### Step 11: Test and Publish
**Objective:** Check totals against source data, test slicers and navigation, then publish. Restrict access to salary and employee-level data.

## 5. Checks Before Publishing
| Screenshot shows | What to check |
|---|---|
| Active 48,006, with 50,000 total and 8,000 exits | Expected 42,000 if the exits are among the 50,000 |
| Attrition trend is 8K in every year | Date relationship and trend measure |
| Hiring trend is flat at about 9K | Hire date measure |
| Attrition by Department axis reaches 60000% | Format as a whole number |
| Tenure and exit tenure are both 10.26 years | Exit tenure should include only leavers |
| Highest 5M and median 2.65M labelled LPA | Convert to about 50 and 26.5 LPA |
| Salary band chart titled “by Department” | Correct the title and value label |
| Every rating bar shows 50K | Rating axis relationship |
| Department promotions show about 0.17bn | Promotion measure |
| Talent table employee % shows 0.00 | Remove or reformat; group by Employee ID |
| “Data on as”, “Dasboard” | Correct to “Data as on”, “Dashboard” |

## 6. Future Enhancements
- Attrition risk prediction
- Exit reason analysis
- Pay equity analysis within the same job level
- Scheduled refresh and row-level security

## 7. Conclusion
The portal brings key HR measures into one view. Verify the items in section 5 before using it for decisions.

*This is an analytics project document, not an official Accenture publication.*
