##  Project Description

This project analyzes the **LAPD Crime Dataset (2020–2024)** to uncover patterns in crime victimization across Los Angeles. The central questions driving the analysis are:

- **Who** is most affected by crime — which age groups and sexes are most frequently victimized?
- **Where** are the highest-risk areas in LA for different demographic groups?
- **When** should people be most cautious — what hours and time periods see the most crime?
- **What** types of crime are most prevalent for the highest-risk groups?

The analysis concludes with a **Poisson regression model** to assess the statistical significance of demographic and geographic predictors of crime frequency.

---

##  Dataset

**Source:** [LAPD Crime Data from 2020 to Present](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nrs-mtv8)

**File:** `Crime_Data_from_2020_to_2024.csv`

**Size:** ~1,004,894 records

### Key Columns

| Column | Description |
|---|---|
| `DR_NO` | Division of Records Number — official file number |
| `Date Rptd` | Date the crime was reported (MM/DD/YYYY) |
| `DATE OCC` | Date the crime occurred |
| `TIME OCC` | Time of occurrence in 24-hour military format |
| `AREA` / `AREA NAME` | LAPD Geographic Area code and name (1–21) |
| `Crm Cd Desc` | Description of the crime type |
| `Vict Age` | Victim's age |
| `Vict Sex` | Victim's sex (F = Female, M = Male, X = Unknown) |
| `Vict Descent` | Victim's descent/ethnicity code |
| `Premis Cd` | Location type where crime occurred |
| `Status Desc` | Current case status |
| `LAT` / `LON` | Geographic coordinates of incident |

---

##  Requirements

```
python >= 3.8
pandas
numpy
matplotlib
seaborn
statsmodels
great_tables (GT)
IPython
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn statsmodels great_tables
```

---

##  How to Run

1. Clone the repository and place `Crime_Data_from_2020_to_2024.csv` in the project root.
2. Open `index.ipynb` in Jupyter Notebook or JupyterLab.
3. Run all cells from top to bottom.

```bash
jupyter notebook index.ipynb
```

---

##  Analysis Overview

### 1. Data Cleaning
- Renamed columns to snake_case for consistency
- Split datetime fields into separate date and time components
- Converted `vict_age` to numeric and filtered to valid age range (1–69)
- Created age bands: `0-17`, `18-24`, `25-34`, `35-44`, `45-54`, `55-64`, `65-69`
- Derived `hour_occurred` from military-format time

### 2. Crime Trend Over Time
A histogram and line chart plot crime reports from 2020 through the end of 2024, revealing year-over-year volume changes.

### 3. Who Is Most Affected? (Age & Sex)
A grouped bar chart and summary table break down crime counts by victim age and sex, showing which demographic combinations are most frequently victimized.

### 4. Where Is the Risk Concentrated? (Area Analysis)
A stacked bar chart of the **top 10 LAPD areas** by total crime count, broken down by victim sex, highlights the geographic hotspots.

### 5. When Does Crime Peak? (Hourly Patterns)
A line chart of crime counts by hour of the day, segmented by victim sex, identifies the most and least dangerous times.

### 6. What Crime Types Drive the Pattern?
A horizontal bar chart shows the **top 10 crime types** for the highest-risk demographic group.

### 7. Statistical Modeling
A **Poisson GLM regression** (18,556 observations, 184 model degrees of freedom) tests the statistical significance of age band, victim sex, their interaction, crime code, and area name as predictors of crime count.

---

##  Key Findings

| Question | Finding |
|---|---|
| Most impacted group | **Females, age 25–34** |
| Highest-risk area | **Central LA** |
| Peak crime hour | **12:00 PM** (secondary peak: 2PM–8PM and 10PM–3AM) |
| Most common crime for top group | **Intimate Partner – Simple Assault** |
| Safest time window | **6AM–10AM** |

- The **25–34 age band** experiences the highest total crime count across all ages.
- **Females are consistently more affected than males** across most age categories.
- **Young adults (18–34) account for ~40% of all crimes.**
- Downtown/Central LA shows **3–5× higher crime rates** than suburban areas.
- High-crime divisions include **77th Street, Newton, and Southeast**.
- Both male and female victims follow similar hourly patterns, suggesting environmental rather than demographic factors drive crime timing.
- The Poisson model confirms that location and demographic group are both statistically significant predictors of crime frequency.

---

##  Project Structure

```
├── Crime_Data_from_2020_to_2024.csv   # Raw dataset (not included in repo)
├── index.ipynb                        # Main analysis notebook
├── index.html                         # Exported notebook (static view)
└── README.md                          # This file
```

---

##  Notes & Limitations

- Records with `vict_age = 0` or age ≥ 70 were excluded from demographic analysis to reduce noise from unknown/missing values.
- Victim sex codes `H` and `X` (Hispanic/Unknown) were present in the data but represent small proportions.
- The dataset reflects **reported** crimes only — actual crime rates may differ.
- Regression results should be interpreted with caution given the large number of categories in `crime_code` and `area_name`.
