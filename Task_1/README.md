<div align="center">

<!-- Animated Typing Header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=3000&pause=1000&color=00D8FF&center=true&vCenter=true&width=850&lines=🚀+CodSoft+Data+Analytics+Internship;🧹+Task+1%3A+Data+Cleaning+%26+Preprocessing;📊+NYC+Motor+Vehicle+Collisions+REST+API+Pipeline" alt="Typing SVG" />

<br/>

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Data Source](https://img.shields.io/badge/API-NYC%20Open%20Data%20Socrata-00A86B?style=for-the-badge&logo=fastapi&logoColor=white)](https://data.cityofnewyork.us/)
[![Status](https://img.shields.io/badge/Task%201-Completed-brightgreen?style=for-the-badge&logo=checkmarx&logoColor=white)]()

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

</div>

## 📌 Project Overview

Welcome to **Task 1** of my **CodSoft Data Analytics Internship**! 🎯  
This project showcases an end-to-end, reproducible **real-world data ingestion, anomaly auditing, data cleaning, and preprocessing** pipeline built with Python and Pandas.

Instead of relying on pre-cleaned static files, this pipeline programmatically fetches **5,000 live operational records** directly from the **NYC Open Data — Motor Vehicle Collisions (Crashes) REST API** (`h9gi-nx95`), saves an immutable raw CSV snapshot, resolves **9 distinct real-world data quality issues**, enforces strict schema types, engineers temporal features, and exports a verified, analysis-ready dataset (`nyc_collisions_cleaned.csv`). ✨

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🗂️ Key Dataset Information

| Feature | Details |
| :--- | :--- |
| 🏷️ **Dataset Name** | Motor Vehicle Collisions — Crashes (NYC Open Data) |
| 🌐 **API Endpoint** | `https://data.cityofnewyork.us/resource/h9gi-nx95.json` |
| ⚡ **Ingestion Method** | Automated HTTP `GET` request via Python `requests` (`$limit=5000`, `crash_date DESC`, no API key required) |
| 📥 **Raw Volume Ingested** | `5,000` rows × `29` raw columns |
| ✅ **Final Output File** | `Task_1/data/cleaned/nyc_collisions_cleaned.csv` (`0` missing values, `0` duplicates) |

---

## 🏗️ Repository Directory Structure

```text
📦 CodSoft_DataAnalytics_Internship/
└── 📂 Task_1/
    ├── 📂 data/
    │   ├── 📂 raw/
    │   │   └── 📄 nyc_collisions_raw.csv          # Immutable raw snapshot from live API pull
    │   └── 📂 cleaned/
    │       └── 📄 nyc_collisions_cleaned.csv      # Cleaned, type-safe, analysis-ready dataset
    ├── 📂 notebooks/
    │   └── 📓 CodSoft_Task1_Data_Cleaning.ipynb   # Granular micro-cell Jupyter Notebook
    ├── 📂 reports/
    │   └── 📝 Task1_Data_Cleaning_Report.md       # Detailed technical audit & preprocessing report
    ├── 📂 visuals/                                # Reserved for diagnostic charts
    └── 📖 README.md                               # Task 1 project documentation
```

---

## 🛠️ Pipeline Highlights & Cleaning Workflow

- 🌐 **Live REST API Ingestion:** Fetched 5,000 real-time crash records via `requests` and persisted a raw CSV backup for offline reproducibility.
- 🔍 **Comprehensive Quality Audit:** Profiled schema data types, null percentages, duplicate keys, and inconsistent categorical strings.
- 🧼 **Text & Schema Standardization:** Converted headers to `snake_case`, stripped extra whitespace, mapped disguised nulls (`"Unspecified"`, `"Unknown"`, `"N/A"`) to `pd.NA`, and unified Title Case.
- 🚫 **Deduplication & Pruning:** Eliminated duplicate rows, dropped `>70%` sparse multi-vehicle columns, and removed redundant nested JSON objects.
- 🧭 **Type Casting & Geospatial Sanitization:** Parsed timestamps, extracted `crash_hour`, replaced invalid `0.0` GPS coordinates with median values, and cast casualty counts to `Int64`.
- 📆 **Feature Engineering & Export:** Derived `crash_year`, `crash_month`, and `crash_day`, verified **0 nulls & 0 duplicates**, and exported the clean CSV.

---

## ⚡ Quick Start

```bash
# 1️⃣ Clone the repository & navigate to Task_1
git clone https://github.com/govind8224/CodSoft_DataAnalytics_Internship.git
cd CodSoft_DataAnalytics_Internship/Task_1

# 2️⃣ Install required dependencies
pip install requests pandas numpy jupyter

# 3️⃣ Launch the Jupyter Notebook
jupyter notebook notebooks/CodSoft_Task1_Data_Cleaning.ipynb
```

📖 For the complete technical breakdown of all **9 data quality issues**, cleaning decisions, and before-vs-after metrics, check out [`reports/Task1_Data_Cleaning_Report.md`](reports/Task1_Data_Cleaning_Report.md).

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 👨‍💻 Author

**Govind Singh Chouhan**  
🎓 B.Tech — Computer Science & Cyber Security | 📊 Data Analytics Intern @ CodSoft  
🔗 GitHub: [@govind8224](https://github.com/govind8224)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:150458,100:00D8FF&height=100&section=footer" width="100%"/>
</div>