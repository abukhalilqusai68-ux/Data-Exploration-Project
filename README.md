[README (2).md](https://github.com/user-attachments/files/36738095/README.2.md)
<div align="center">

# 🌍 Global Health Analytics

### From raw World Bank data to an interactive Power BI health dashboard

**Data Exploration Project · Power BI · DAX · Power Query**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=222222)
![Data Source](https://img.shields.io/badge/Data-World%20Bank-1F6E5A)
![Coverage](https://img.shields.io/badge/Countries-30-1F6E5A)
![Records](https://img.shields.io/badge/Fact%20Rows-600-9A4E2C)
![Period](https://img.shields.io/badge/Period-2000--2020-9A4E2C)

</div>

---

## 📌 Project Overview

**Global Health Analytics** is an interactive Power BI project that explores demographic, healthcare, health-outcome, and nutrition indicators across **30 selected countries**.

The project follows an end-to-end data analytics workflow: selecting a public dataset, profiling and cleaning the source in **Power Query**, building a relational data model, developing reusable **DAX measures**, and designing a five-page interactive dashboard.

The main objective is to make country-level health indicators easier to compare, identify patterns over time, and explore how healthcare resources and health outcomes vary across the selected countries.

> **Important scope note:** This report analyzes a selected group of 30 countries. It should not be interpreted as a complete ranking or census of every country worldwide.

## 🎯 Project Objectives

- Explore demographic and health indicators across countries and years.
- Assess the quality and completeness of the downloaded dataset.
- Clean and transform the source data using Power Query.
- Build a dimensional data model with clear one-to-many relationships.
- Create reusable DAX measures for summary indicators and comparisons.
- Present trends, country comparisons, geographic patterns, and nutrition risks.
- Enable interactive filtering and country-level drill-through analysis.

## 📊 Dashboard Preview

The report contains five pages, each focused on a different analytical area.

### 1. Population Overview

![Population Overview](github_assets/dashboard/01-population-overview.png)

Explores female population trends, life expectancy, birth and death rates, fertility, and country comparisons.

### 2. Healthcare Resources

![Healthcare Resources](github_assets/dashboard/02-healthcare-resources.png)

Compares health expenditure, physicians, nurses and midwives, and hospital-bed availability.

### 3. Health Outcomes

![Health Outcomes](github_assets/dashboard/03-health-outcomes.png)

Explores infant and child mortality, DPT immunization, tuberculosis incidence, and geographic patterns.

### 4. Nutrition & Risk

![Nutrition and Risk](github_assets/dashboard/04-nutrition-and-risk.png)

Compares undernourishment, anemia, and overweight prevalence across countries and over time.

### 5. Country Profile

![Country Profile](github_assets/dashboard/05-country-profile.png)

A drill-through page that presents selected-country indicators and historical trends.

---

## 🗂️ Dataset Description

### Source

The project uses the **World Bank – Health, Nutrition and Population Statistics** dataset.

- [World Bank DataBank – Health, Nutrition and Population Statistics](https://databank.worldbank.org/source/health-nutrition-and-population-statistics)
- [World Bank Data Catalog – Dataset information](https://datacatalog.worldbank.org/search/dataset/0037652/health-nutrition-and-population-statistics)

The downloaded Excel workbook contains two worksheets:

| Worksheet | Purpose |
|---|---|
| `Data` | Country-year observations and indicator values |
| `Series - Metadata` | Indicator descriptions, source notes, definitions, and metadata |

### Dataset Snapshot

| Property | Value |
|---|---:|
| Selected countries | 30 |
| Observed years | 20 |
| Intended time window | 2000–2020 |
| Excluded year | 2008 |
| Final fact-table rows | 600 |
| Original source columns | 25 |
| Fact-table columns after removing two descriptive fields | 23 |

The analytical grain is **one row per country per observed year**. Since 2008 is not available in the supplied extract, the selected period contains 20 observed years per country: `30 × 20 = 600` country-year records.

### Indicator Catalogue

The source extract contains four identifying fields and 21 indicator fields.

| Group | Indicator fields |
|---|---|
| Identifiers | Year, Year Code, Country Name, Country Code |
| Demographics | Female Population; Life Expectancy; Birth Rate; Death Rate; Fertility Rate; Urban Population (%) |
| Healthcare resources and financing | Physicians per 1,000 people; Nurses and Midwives per 1,000 people; Hospital Beds per 1,000 people; Health Expenditure per Capita; Health Expenditure (% GDP) |
| Health outcomes | Infant Mortality Rate; Under-5 Mortality Rate; Maternal Mortality Ratio; Neonatal Mortality Rate; DPT Immunization (%); Skilled Birth Attendance (%); Tuberculosis Incidence |
| Nutrition | Anemia Prevalence (%); Overweight Prevalence (%); Undernourishment (%) |

**Measurement units matter.** Examples include years for life expectancy, births or deaths per 1,000 people, mortality per 1,000 live births, maternal mortality per 100,000 live births, and current US dollars for health expenditure per capita. Percentage indicators are retained as percentage values in the source and formatted appropriately in the report.

---

## 🧹 Data Preparation and Cleaning

Data preparation was performed in **Power Query Editor**. The steps were recorded as query transformations so the workflow can be inspected and refreshed.

### Main cleaning workflow

1. **Import the workbook**  
   Imported the `Data` and `Series - Metadata` worksheets and opened the data in Power Query before loading it into the model.

2. **Profile the source**  
   Enabled Column Quality, Column Distribution, and Column Profile. Profiling was switched to the entire dataset rather than only the preview sample.

3. **Remove non-data rows**  
   Removed the five trailing rows from the initial extract, leaving the 600 selected country-year observations.

4. **Handle missing-value markers**  
   Replaced the source marker `..` with Power Query `null`. Missing observations were kept as missing values rather than being converted to zero or filled with invented values.

5. **Set data types**  
   Assigned text types to identifiers, whole-number types where appropriate, and decimal-number types to measured indicators.

6. **Rename indicator columns**  
   Replaced long source labels with readable names to make the model and DAX formulas easier to maintain.

7. **Check duplicate country-year keys**  
   Used `Country Code` and `Year` to check for duplicate observations. The duplicate-check query returned no duplicate records.

8. **Validate and review unusual values**  
   Created a validation query for selected logical ranges and an IQR-based outlier analysis query. Potential outliers were reviewed rather than automatically deleted.

9. **Prepare model tables**  
   Created the fact and dimension tables, then disabled load for supporting/staging queries that were not required in the semantic model.

### Missing Values and Outliers

- Missing values remain `null`; they are not treated as zero.
- DAX averages use available observations and do not invent missing measurements.
- An IQR flag means a value is statistically unusual relative to the selected distribution; it does **not** automatically mean the source value is wrong.
- Potentially valid country differences were retained unless there was evidence of a data-quality error.

---

## 🧱 Data Model

The report uses a simple **star-schema structure** with one fact table and two dimension tables.

```mermaid
erDiagram
    DimCountry ||--o{ FactHealth : "Country Code"
    DimYear ||--o{ FactHealth : "Year"

    DimCountry {
        string Country_Code PK
        string Country_Name
    }

    DimYear {
        int Year PK
        string Year_Code
    }

    FactHealth {
        string Country_Code FK
        int Year FK
        number Female_Population
        number Life_Expectancy
        number Birth_Rate
        number Death_Rate
        number Fertility_Rate
        number Health_Indicators
    }
```

### Model Tables

| Table | Rows | Columns | Role |
|---|---:|---:|---|
| `FactHealth` | 600 | 23 | Stores country-year indicator observations |
| `DimCountry` | 30 | 2 | Stores country code and country name |
| `DimYear` | 20 | 2 | Stores year and year code |

### Relationships

| One side | Many side | Cardinality | Cross-filter direction |
|---|---|---|---|
| `DimCountry[Country Code]` | `FactHealth[Country Code]` | One-to-many (1:*) | Single |
| `DimYear[Year]` | `FactHealth[Year]` | One-to-many (1:*) | Single |

The dimension tables provide descriptive fields and filter the central fact table. This supports consistent filtering across report pages.

---

## 🧮 DAX Measures

The project uses reusable measures rather than relying only on implicit visual aggregations.

| Measure | Purpose |
|---|---|
| `Total Female Population` | Sums female population for the latest year in the current year-filter context |
| `Average Life Expectancy` | Calculates average life expectancy |
| `Average Birth Rate` | Calculates average birth rate |
| `Average Death Rate` | Calculates average death rate |
| `Average Fertility Rate` | Calculates average fertility rate |
| `Average Health Expenditure` | Calculates average health expenditure per capita |
| `Average Infant Mortality` | Calculates average infant mortality rate |
| `Average DPT Immunization` | Calculates average DPT coverage and scales it for percentage formatting |
| `Average Urban Population` | Calculates average urban population share and scales it for percentage formatting |
| `Country Count` | Counts distinct country codes in the current filter context |

### Example: Latest-Year Female Population

```dax
Total Female Population =
VAR LatestYear = MAX(DimYear[Year])
RETURN
    CALCULATE(
        SUM(FactHealth[Female Population]),
        DimYear[Year] = LatestYear
    )
```

This measure identifies the latest year in the active filter context and calculates female population for that year. It avoids summing the same country's population across multiple years.

### Example: Urban Population Share

```dax
Average Urban Population =
DIVIDE(
    AVERAGE(FactHealth[Urban Population (%)]),
    100
)
```

The source field is stored as percentage points. Dividing by 100 produces a decimal share that can be formatted as a percentage in Power BI.

**Interpretation note:** measures named `Average` are simple, unweighted averages across available country-year observations in the current filter context. They are not population-weighted averages.

---

## 📈 Dashboard Features

| Feature | How it is used |
|---|---|
| Country slicer | Filters the report by country |
| Year slicer | Filters the report by year |
| KPI cards | Summarize headline health indicators |
| Area and line charts | Show changes over time |
| Clustered bar/column charts | Rank and compare countries |
| Scatter chart | Explore associations between indicators |
| Matrix with conditional formatting | Compare healthcare-resource values |
| Pie chart | Show female-population shares within the selected top-four group |
| Azure Map | Display geographic patterns |
| Drill-through | Open a country-specific profile from a country data point |
| Navigation buttons | Move between the five report pages |

The country drill-through interaction was tested: selecting a country from a supporting visual opens the Country Profile page with the selected country context.

---

## ✅ Validation and Analytical Notes

The project includes several checks intended to reduce reporting errors:

- The final `FactHealth` query contains 600 rows and 23 columns.
- `DimCountry` contains 30 unique country codes.
- `DimYear` contains 20 unique observed years.
- Duplicate checking was performed using the country-year key.
- Selected health indicators were checked against logical value ranges.
- The IQR query identifies potential outliers for review; it does not automatically remove them.
- Country and year filtering and country drill-through were tested in Power BI.

### Important interpretation notes

1. **Female population is not total population.** The population measure in this project represents the female population indicator.
2. **The year 2008 is unavailable in the supplied extract.** It is excluded from the modeled analysis rather than being treated as zero.
3. **Averages are unweighted.** A simple average across countries does not represent the population-weighted experience of all people in the selected countries.
4. **The top-four pie chart is a subset comparison.** Its slices represent the female-population shares within the displayed top-four countries, not each country's share of the world's total population.
5. **Association is not causation.** Scatter plots can reveal patterns between spending and outcomes, but they do not establish that one indicator causes another.

---

## 🚀 How to Open the Project

### Requirements

- Microsoft Power BI Desktop (Windows).
- The project `.pbix` file.
- The original Excel workbook if you need to refresh the Power Query source.

### Steps

1. Clone or download this repository.
2. Open `powerbi/Global_Health_Analytics_Final.pbix` in Power BI Desktop.
3. Wait for the report and model to load.
4. Use the Country and Year slicers to explore the report.
5. To inspect one country's history, right-click a country in a suitable visual and choose **Drill through → Country Profile**.

### Refreshing the source data

If Power BI asks for the Excel source path when refreshing:

1. Keep the source workbook in the repository's `data/` folder.
2. In Power BI Desktop, open **Transform data**.
3. Open **Data source settings** and update the workbook path if required.
4. Apply the changes and refresh the model.

> The `.pbix` file is a Power BI binary report. GitHub can store it for download, but it cannot render the interactive report directly in the repository browser.

---

## 📁 Recommended Repository Structure

Use this structure when uploading the project files:

```text
Global-Health-Analytics/
│
├── README.md
│
├── powerbi/
│   └── Global_Health_Analytics_Final.pbix
│
├── data/
│   └── P_Data_Extract_From_Health_Nutrition_and_Population_Statistics.xlsx
│
├── assets/
│   └── dashboard/
│       ├── 01-population-overview.png
│       ├── 02-healthcare-resources.png
│       ├── 03-health-outcomes.png
│       ├── 04-nutrition-and-risk.png
│       └── 05-country-profile.png
│
├── docs/
│   ├── Global_Health_Analytics_Report.pdf
│   └── Global_Health_Analytics_Project_Journey.pdf
│
└── presentation/
    └── Global_Health_Analytics_Project_Journey.pptx
```

This is a recommended layout. Include only files that you actually upload to the repository.

---

## 👥 Team Members

| Team Member |
|---|
| **Qusai Riyad Shafiq Abu Khalil** |
| Laith Firas Ali Al-Asafrah |
| Ziad Fadi Ata Al-Buraisi |
| Bahaa Al-Din Mohammad Hussein Bashatweh |

**Course:** Data Exploration  
**Instructor:** محمد سمير فنطول العون  
**Project Period:** 13–19 December 2026

> University IDs are intentionally omitted from this public-facing README. Keep student identifiers in the university submission copy, or use a private repository if they must be published.

---

## 📚 Data Source and Attribution

The health and population indicators are sourced from the World Bank's **Health, Nutrition and Population Statistics** database.

- [World Bank DataBank](https://databank.worldbank.org/source/health-nutrition-and-population-statistics)
- [World Bank Data Catalog](https://datacatalog.worldbank.org/search/dataset/0037652/health-nutrition-and-population-statistics)

The World Bank catalog identifies the dataset as public and lists a **Creative Commons Attribution 4.0 (CC BY 4.0)** license. Refer to the source page for the applicable terms and attribution requirements. This source-data license does not automatically define the license for every project artifact in this repository.

---

<div align="center">

**Global Health Analytics**  
*Explore the indicators. Understand the patterns. Compare the countries.*

</div>
