# 🎓 Student Performance — Overview, Academic, Behavioral & Student Profile Analytics Dashboard
### Power BI-Based Data Modelling, DAX KPI Analysis, Bookmark Navigation, Drillthrough & Interactive Reporting Project

> *"Turn raw student records into clear insights and smarter decisions."*

**Author:** Gosai Kishal
**Project File:** `Student_Performance_Dashboard.pbix`

---

## 📋 Table of Contents

- 📌 Overview
- 🎯 Problem Statement
- ✨ Key Features
- 🏗️ Project Structure
- 🔄 Project Workflow
- 📥 Part A — Dataset & Preparation
- 📊 Part B — Analysis, Visualisation & Dashboard
- 🛠️ Tech Stack
- 📈 Results & Insights
- 🚀 How to Use
- 🏆 Advantages
- 👤 Author
- 🙏 Acknowledgements
- 🔗 Project Files
- 📸 Screenshots
- ✅ Things to Check Before Submitting

---

## 📌 Overview

The **Student Performance Dashboard** is an interactive two-page Microsoft Power BI report built on a synthetic school dataset: **1,000 students**, **30,000 exam scores**, **100,000 attendance records** and **6,500 behaviour records**, covering **June 2024 – June 2025**.

It gives teachers and school leaders one overview page with KPIs, academic and behavioural views, and a drillthrough **Student Profile** page for any single student.

**This project demonstrates how to:**

- Model students, scores, attendance and behaviour in a star-style schema (one `Students` dimension, three fact tables).
- Write DAX for average score, percentage score, attendance rate, total students and behaviour count.
- Clean attendance data in Power Query (typed columns, blank reasons filled).
- Build KPI cards, bar charts, a line chart, a donut chart, a detailed table and dropdown slicers.
- Switch the page between **Normal, Academic and Behavioral** views with bookmarks and buttons.
- Add a **drillthrough** page that opens a student's full profile.
- Design a consistent left-hand navigation and filter panel.

---

## 🎯 Problem Statement

**Objective:** Analyse a school's student scores, attendance and behaviour, and present the results in an interactive Power BI dashboard that teachers can filter by class, section, subject and term.

| Task | Skills Tested | Project Implementation |
|------|--------------|------------------------|
| 1. Dataset Import | CSV loading | 4 CSV tables loaded |
| 2. Data Preparation | Power Query | Promoted headers, typed columns, cleaned attendance `Reason` |
| 3. Data Modelling | Relationships | `Attendance`, `Scores`, `Behavior` linked many-to-one to `Students` |
| 4. KPI Cards | DAX, formatting | Total Students, Average Score, Average Attendance |
| 5. Academic Analysis | Aggregation | Average score by subject, class and term |
| 6. Behaviour Analysis | Categorisation | Behaviour type donut chart |
| 7. Student Detail | Tables | Score detail table with % Score per exam |
| 8. Student Profile | Drillthrough | Single-student page with scores and behaviour notes |
| 9. Interactivity | Bookmarks, slicers | Normal / Academic / Behavioral views, 4 dropdown slicers |

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 👩‍🎓 Total Students | Distinct count of `StudentID` |
| 📝 Average Score | Average of exam `Score` |
| 📅 Average Attendance | Present records ÷ all attendance records |
| 📊 % Score | Total score ÷ total maximum score |
| 📚 Score by Subject | Clustered bar chart (Average Score and Total Students) |
| 🏫 Score by Class | Clustered bar chart for classes 1–12 |
| 📉 Score by Term | Line chart across Term 1, 2 and 3 |
| 🧭 Behaviour Mix | Donut chart by behaviour type |
| 📋 Student Score Table | Name, ID, class, section, subject, exam type, score, max score, % Score |
| 🔖 Bookmark Views | Normal, Academic and Behavioral view buttons |
| 🔎 Drillthrough | Right-click a student to open the **Student Profile** page |
| 🎚️ Filters Panel | Class, Section, Subject and Term dropdown slicers |

---

## 🏗️ Project Structure

```
📦 student-performance-dashboard/
│
├── 📄 Student_Performance_Dashboard.pbix        ← Main Power BI report
│   ├── Page 1 (Student Overview)           ← KPIs, charts, table, slicers, bookmarks
│   └── Page 2 (Student Profile)            ← Drillthrough page for one student
│
├── 📁 Dataset/                             ← Source CSV files (not embedded)
│   ├── Students.csv
│   ├── Scores.csv
│   ├── Attendance.csv
│   └── Behavior.csv
│
└── 📄 README.md                            ← Project documentation
```

### Report Pages

| Page | Title on Report | Contents |
|------|----------------|----------|
| 1 | Student Overview | Total Students, Average Score and Average Attendance cards; score by subject, class and term; behaviour donut; student score table; Class / Section / Subject / Term slicers; Normal / Academic / Behavioral buttons |
| 2 | Student Profile *(drillthrough)* | Student ID, Name, Class and Section cards; score table; behaviour type and notes table; back button |

---

## 🔄 Project Workflow

```
   4 CSV Source Files
          │
          ▼
   Power Query (headers, types, attendance cleaning)
          │
          ▼
   Data Model
   (Attendance · Scores · Behavior)  ──many-to-one──▶  Students
          │
          ▼
   DAX Measures (Measure table)
          │
          ├──────────────────────┐
          ▼                      ▼
   Student Overview        Student Profile
   (KPIs, charts, table)   (drillthrough)
          │                      │
          └──────────┬───────────┘
                     ▼
        Interactive 2-Page Dashboard
```

---

## 📥 Part A — Dataset & Preparation

### 📝 1. Dataset

| Table | Rows | Purpose |
|-------|------|---------|
| Students | 1,000 | Student ID, name, gender, class (1–12), section (A/B/C), performance category |
| Scores | 30,000 | Subject, exam type, score, max score (100), term |
| Attendance | 100,000 | Date, status (Present / Absent), reason |
| Behavior | 6,500 | Date, behaviour type, teacher notes |
| Measure | 1 | Empty helper table that holds the DAX measures |

**Dimensions of the data**

- 5 subjects: Math, Science, English, History, Geography
- 3 exam types: Unit Test, Mid Term, Final Exam
- 3 terms: Term 1, Term 2, Term 3
- 5 behaviour types: Disruptive, Late, Helpful, Participative, Absent without notice
- Attendance and behaviour dates: 16 Jun 2024 – 16 Jun 2025

### 🧹 2. Data Preparation (Power Query)

- Promoted headers and set data types on all four tables.
- On `Attendance`, replaced blank `Reason` values with `null`, trimmed text, then filled blanks with **"was present"** so every row has a reason.
- Added `Performance Category` to `Students` (a Low / Medium label) for use in the report.
- Kept all measures in a separate **Measure** table.

### 🔗 3. Data Model Relationships

| From (Many) | To (One) | Type |
|-------------|----------|------|
| `Attendance[StudentID]` | `Students[StudentID]` | Many-to-one, single direction |
| `Scores[StudentID]` | `Students[StudentID]` | Many-to-one, single direction |
| `Behavior[StudentID]` | `Students[StudentID]` | Many-to-one, single direction |

All three relationships are active, so a class, section or student selection filters scores, attendance and behaviour together.

---

## 📊 Part B — Analysis, Visualisation & Dashboard

### 💳 4. DAX Measures

| Measure | Logic |
|---------|-------|
| Total Students | `DISTINCTCOUNT(Students[StudentID])` |
| Average Score | `AVERAGE(Scores[Score])` |
| % Score | `DIVIDE(SUM(Scores[Score]), SUM(Scores[MaxScore]), 0)` |
| Average Attendance | `DIVIDE(CALCULATE(COUNTROWS(Attendance), Attendance[Status] = "Present"), COUNTROWS(Attendance), 0)` |
| Behavior Count | `COUNTROWS(Behavior)` |
| Student Class | `SELECTEDVALUE(Students[Class])` — shows the class on the profile page |

### 📉 5. Charts & Visuals

| Page | Visuals |
|------|---------|
| 1 — Student Overview | 3 KPI cards (Total Students, Average Score, Average Attendance), clustered bar (score by subject), clustered bar (score by class), line chart (score by term), donut chart (behaviour type), table (student score detail) |
| 2 — Student Profile | Cards (Student ID, Name, Class, Section), table (scores with % Score), table (behaviour type and notes), back button |

### 🎚️ 6. Filters & Interactivity

- **Left filter panel:** dropdown slicers for **Class, Section, Subject and Term**.
- **Bookmark buttons:** **Normal view**, **Academic view** and **Behavior view** change which visuals are shown on the overview page.
- **Left navigation icons:** quick access buttons in the side panel.
- **Drillthrough:** right-click a student and choose *Drillthrough → Student Profile*; the page filters to that `StudentID`, and the back button returns to the overview.
- **Cross-filtering:** selecting a bar, slice or term filters the other visuals.

---

## 🛠️ Tech Stack

| Tool / Feature | Purpose |
|----------------|---------|
| 📊 Microsoft Power BI Desktop | Report and dashboard |
| 🧹 Power Query | Cleaning and typing data |
| 🧮 DAX | KPIs and ratios |
| 🔗 Data Model | One dimension, three fact tables |
| 🔖 Bookmarks & Buttons | Normal / Academic / Behavioral views |
| 🔎 Drillthrough | Student Profile page |
| 📈 Bar, Line, Donut, Card, Table | Visual analysis |
| 🎚️ Slicers | Interactivity |
| 🎨 Fluent 2 Theme | Report styling |

---

## 📈 Results & Insights

*Calculated from the loaded data (no filters applied):*

| Metric | Value |
|--------|-------|
| Total students | 1,000 (525 male, 475 female) |
| Classes / Sections | 12 classes · 3 sections (A 352, B 318, C 330) |
| Exam score records | 30,000 |
| Average score | 49.87 out of 100 |
| % Score (total ÷ max) | 49.87% |
| Average attendance | 90.05% (90,048 present, 9,952 absent) |
| Behaviour records | 6,500 |
| Performance category | Medium 972 · Low 28 |

**Average score by subject:** Math 50.78 · Science 49.96 · English 49.82 · History 49.55 · Geography 49.24.

**Average score by term:** Term 1 – 49.73 · Term 2 – 49.62 · Term 3 – 50.26.

**Average score by section:** A 50.20 · C 49.85 · B 49.52.

**Average score by class:** highest Class 3 (50.79), lowest Class 12 (48.93).

**Behaviour mix:** Disruptive 1,333 · Late 1,302 · Helpful 1,299 · Participative 1,294 · Absent without notice 1,272.

> 💡 **Insight:** Scores are very evenly spread across subjects, terms, classes and sections (all within about 2 points of 50). This is typical of a synthetic dataset, so the dashboard's value is in the filtering and drillthrough design rather than in strong performance differences.

---

## 🚀 How to Use

1. Open `Student_Performance_Dashboard.pbix` in **Microsoft Power BI Desktop**.
2. If prompted, point Power Query to the folder holding the four CSV files, then click **Refresh**.
3. Start on **Student Overview** to read the KPI cards and charts.
4. Use the **Class, Section, Subject and Term** dropdowns to filter the page.
5. Click **Normal view / Academic view / Behavior view** to change the focus.
6. Right-click a student in the table and choose **Drillthrough → Student Profile**.
7. Use the **back button** to return to the overview.

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎯 Teacher-Ready | KPIs, charts and a detail table on one page |
| 🧮 Clean DAX | Simple, readable measures held in one table |
| 🔖 Focused Views | Bookmarks switch between academic and behaviour analysis |
| 🔎 Student Drillthrough | Full profile of any student in two clicks |
| 🎚️ Interactive | Four slicers filter every visual |
| 🔗 Reliable Model | One `Students` table filters all fact tables |

---

## 👤 Author

**Gosai Kishal**
🎓 Role: Student | Power BI & Data Analysis Enthusiast

🛠️ **Skills Demonstrated:**

- Data Modelling
- DAX Measures
- Power Query Cleaning
- Bookmarks & Drillthrough
- Data Visualisation
- Interactive Dashboards

> *"Good dashboards don't just show data — they make the next question easier to ask."*

---

## 🙏 Acknowledgements

- **Dataset:** Synthetic school dataset (students, scores, attendance, behaviour). Add the exact source if provided by your institute.
- **Tool:** Microsoft Power BI Desktop.

---

## 🔗 Project Files

Access the project explanation video:

📂 [Open Student Performance Project Explanation on Google Drive](#) ← *replace with your link*

---

## 📸 Screenshots

**Screenshot 1 — Student Overview**






**Screenshot 2 — Student Profile (Drillthrough)**


---

## ✅ Things to Check Before Submitting

- **Page name typo:** the first page is named **"Sttudents overview"** in the file (extra "t"). Rename it to *Student Overview*.
- **Local file paths:** the CSV sources point to a folder on your computer (`...\practical exam\Dataset\`). Update the path if the files move, then refresh.
- **Performance Category:** only two values exist (Low 28, Medium 972) and there is no High group. Check that the rule behind this column is what you intended.
- **No date table:** `Attendance[Date]` and `Behavior[Date]` are not linked to a dedicated calendar table, so there are no month or year trend visuals. Add a `DimDate` if you want time analysis.
- **Unused items:** the `Behavior Count` measure and the `Gender` column are in the model but not used in any visual. Either add a visual for them or remove them.
- **Synthetic data:** scores are almost uniformly random (mean ≈ 50), so avoid drawing real-world conclusions from them.

---

*Made with ❤️ and ☕*

*Last updated: 3 December, 2026*
