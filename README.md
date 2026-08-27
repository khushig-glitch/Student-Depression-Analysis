# Student Mental Health & Lifestyle Analysis — SQL Server + Tableau

A dashboard analyzing how lifestyle and academic factors (sleep, study hours, academic pressure, financial stress, study satisfaction) relate to student counts, built with **SQL Server** for data preparation and **Tableau** for visualization.

> This project uses SQL Server purely as the cleaning/staging layer before the data is brought into Tableau — no cloud warehouse (Snowflake/AWS) is involved here, unlike the energy consumption project.

---

## 🧩 Project Workflow

1. **SQL Server (Data Preparation)**
   - Imported the raw dataset into SQL Server
   - Modified/standardized the `Gender` column
   - Added a derived `Age Group` column
   - Reviewed column distributions across the remaining fields
   - Added an `Index` column and updated/cleaned the `Depression` column

2. **Tableau**
   - Installed Tableau Desktop and connected it directly to the SQL Server database
   - Built individual charts: Academic Pressure & Student Count, Financial Stress & Student Count, Study Satisfaction & Student Count, Sleep Duration & Student Count, Study Hours & Student Count
   - Assembled all charts into the Student Count Analysis Dashboard
   - Published the report to Tableau Cloud

---

## 📊 Dashboard: Student Count Analysis

- **Sleep Duration & Student Count** — student counts across sleep duration buckets (Less than 5 hours, 5–6 hours, 7–8 hours, More than 8 hours)
- **Study Hours & Student Count** — student counts across study hours (0–12)
- **Study Satisfaction & Student Count** — student counts across satisfaction levels (1–5)
- **Academic Pressure & Student Count** — student counts across academic pressure levels (1–5)
- **Financial Stress & Student Count** — student counts across financial stress levels (1–5)

---

## 🛠️ Tools Used
- **Microsoft SQL Server** – data import, cleaning, and column engineering
- **Tableau Desktop** – live connection to SQL Server, chart building, dashboard assembly
- **Tableau Cloud** – report publishing

---

## 📁 Repository Structure

```
tableau-student-depression-dashboard/
│
├── README.md
├── StudentCountAnalysis.twbx     # Tableau packaged workbook (if included)
└── screenshots/
    └── student-count-analysis-dashboard.png
```

---

## 📌 Dataset

This project uses a student lifestyle and mental health dataset, examining how sleep, study habits, and stress-related factors relate to reported depression.

### Column Dictionary (as engineered in SQL Server)

| Column | Description |
|---|---|
| `Index` | Sequential row identifier added during SQL Server preparation |
| `Gender` | Student's gender (standardized/cleaned) |
| `Age Group` | Derived age bucket added during SQL Server preparation |
| `Academic Pressure` | Self-reported academic pressure level (scale 1–5) |
| `Study Satisfaction` | Self-reported study satisfaction level (scale 1–5) |
| `Sleep Duration` | Sleep duration bucket (Less than 5 hours, 5–6 hours, 7–8 hours, More than 8 hours) |
| `Study Hours` | Number of hours spent studying (0–12) |
| `Financial Stress` | Self-reported financial stress level (scale 1–5) |
| `Depression` | Indicator of reported depression, cleaned/updated during SQL Server preparation |

*(Update this table with any additional source columns not shown in the dashboard visuals, such as CGPA, work pressure, or suicidal thoughts fields if present in your raw file.)*

The raw file is larger than GitHub's comfortable size limit, so it's hosted externally:

**📥 Download the dataset:** [Google Drive link](PASTE_YOUR_DRIVE_LINK_HERE)

> Make sure sharing is set to "Anyone with the link → Viewer" on Google Drive so the link works for anyone visiting this repo.

---

## 🚀 How to Use

1. Clone or download this repository.
2. Download the dataset from the [Google Drive link](PASTE_YOUR_DRIVE_LINK_HERE) above, or import it into your own SQL Server instance and apply the cleaning steps above.
3. Open `StudentCountAnalysis.twbx` in Tableau Desktop (if included) and point the data source to your SQL Server connection.
4. Explore the Student Count Analysis Dashboard across sleep, study hours, satisfaction, academic pressure, and financial stress.

---

## 📷 Preview

See the `screenshots/` folder for a preview of the dashboard.

---

## ⚠️ A Note on Sensitive Data

This dataset touches on student depression and mental health. Since it's being made public on GitHub, double-check it's genuinely anonymized/synthetic (no names, student IDs traceable to real individuals, or other identifying details) before uploading it anywhere public.

---

## 🙋 About

This project was built as a hands-on exercise to practice SQL Server data cleaning and column engineering, combined with Tableau for exploratory dashboarding and Tableau Cloud publishing.
