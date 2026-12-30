# Beyond the Case Count: Burden, Risk and Surveillance Gaps in Global Malaria

## Introduction

Malaria is preventable and curable, yet it remains one of the world's leading infectious disease threats. The WHO estimated 228 million cases and 405,000 deaths worldwide in 2018. Children under 5 account for 67% of those deaths, and the WHO African Region carries a disproportionate share of the burden: 93% of cases and 94% of deaths.

Malaria data is hard to interpret, because three questions are easily confused:

- **How many cases are health systems recording?**  
  Reported counts depend on testing, access to care and reporting capacity, so they are a measure of detection and not of disease.
  
- **How many cases are likely occurring?**   
  Modelled estimates correct for under-reporting and give the best available picture of true burden, with stated uncertainty.

- **How likely is an individual to be infected?**  
  Incidence per 1,000 people at risk adjusts for population size, so countries of very different sizes can be compared fairly.

Reading only one of these can lead to poor decisions. Case counts alone favour large countries, incidence alone hides where most people are affected, and reported counts alone mistake better surveillance for a worsening epidemic. This project brings all three together.

## Project Aim

To give global and country-level decision-makers one evidence base for deciding where malaria resources, prevention and surveillance investment will have the greatest effect.

**Objectives**

1. Identify where malaria cases and deaths are concentrated, by country and WHO region.
2. Measure individual risk by identifying high-incidence countries that rankings by case count overlook.
3. Determine whether cases and deaths are falling, and whether deaths are falling faster than cases.
4. Find countries where deaths are high relative to cases, which can point to weaknesses in diagnosis and treatment.
5. Measure what share of estimated cases is being detected, and find the countries with the weakest reporting.
6. Translate findings into stakeholder-specific recommendations.

## The Dataset
The datasets were sourced from Kaggle.
The analysis draws on three datasets covering 108 countries across 6 WHO regions. 

| Dataset | Rows | Measures | Coverage |
|---|---|---|---|
| `reported_numbers.csv` | 1944 | Cases and deaths recorded by health systems | 2000-2017 |
| `estimated_numbers.csv` | 856 | Modelled cases and deaths (median, minimum, maximum) | 2010-2017 |
| `incidence_per_1000_pop_at_risk.csv` | 2033 | New cases per 1,000 people living in at-risk areas | 2000 -2018 |


## Tools Used
Power BI and Excel

## Data Cleaning

Data cleaning was done using Power Query in Excel.

### Estimated Numbers Table
- Removed the `No. of cases` and `No. of deaths` columns, since they held the same values as the separate median, minimum and maximum columns.
- Changed the minimum and maximum columns to whole numbers.

### Incidence per 1,000 Population at Risk Table
- Renamed `No. of cases` to `Incidence_per_1000`, so the rate is not mistaken for a case count.

### Reported Numbers Table
- Changed the case and death columns to whole numbers.

### Other data cleaning steps
- Duplicates were checked for (none were found), and country names were standardised by removing extra qualifiers (for example, "Bolivia (Plurinational State of)" became "Bolivia").  
- The WHO region of Congo was also corrected from the Americas to Africa in each table. 
- Null values were kept as nulls and not replaced with zeros, because "not reported" and "zero cases" mean different things in surveillance data.
- Rows where both cases and deaths were null were also kept, because they show country-years with no reported data.

### 1. Dirty Data - Estimated Numbers Table(Before)
  <img width="1862" height="797" alt="Dirty data" src="https://github.com/user-attachments/assets/5e9fb584-400f-4d68-96f6-b5d7255419d7" />

### 2. Clean Data - Estimated Numbers Table (After) 
  <img width="1627" height="819" alt="Cleaned data" src="https://github.com/user-attachments/assets/a5b36ec4-9908-479e-a4c8-3b2890f5fdde" />


## Analysis

### Measures (DAX)

```dax
Estimated Cases = SUM(estimated_numbers[No. of cases_median])

Estimated Deaths = SUM(estimated_numbers[No. of deaths_median])

Reported Cases = SUM(reported_numbers[No. of cases])

Reported Deaths = SUM(reported_numbers[No. of deaths])

Global Share of Burden =
DIVIDE(
    [Estimated Cases],
    CALCULATE(
        [Estimated Cases],
        REMOVEFILTERS(estimated_numbers[Country], estimated_numbers[WHO Region])
    ))

Deaths per 1000 Cases =
DIVIDE([Estimated Deaths], [Estimated Cases]) * 1000

Average Incidence = AVERAGE(incidence_per_1000_pop_at_risk[Incidence_per_1000])

Reporting Completeness = DIVIDE([Reported Cases], [Estimated Cases])
```
- Each country's (or region's) estimated cases are divided by the global total for the selected years. `REMOVEFILTERS` clears the country and region filters in the denominator, so the share is always out of the world total, even when only the top 10 countries are displayed.
- Estimated measures use the median columns, which resist the skew in modelled uncertainty ranges.
- Reporting completeness is only meaningful for 2010-2017, when both reported and estimated figures exist.
- Deaths per 1,000 cases and reporting completeness are limited in the visuals to countries with more than 200,000 estimated cases.
  

### Data Modelling

Two lookup (dimension) tables were created so that one set of filters can work across all three data tables, which cover different time spans.

| Table | Contents | Purpose |
|---|---|---|
| `Year` | Distinct years from all three tables | One year slicer filters every table |
| `Country` | Distinct countries from all three tables, with their WHO regions | One country and region filter works across every table |

  <img width="1202" height="717" alt="Data Model" src="https://github.com/user-attachments/assets/87ca3c12-6202-4ea4-9937-76951b5fc239" />

### Relationships

`Year` and `Country` were each connected to `estimated_numbers`, `reported_numbers` and `incidence_per_1000_pop_at_risk` with one-to-many relationships. The lookup tables sit on the "one" side, and each data table sits on the "many" side.

| From (one) | To (many) |
|---|---|
| `Year[Year]` | `estimated_numbers[Year]` |
| `Year[Year]` | `reported_numbers[Year]` |
| `Year[Year]` | `incidence_per_1000_pop_at_risk[Year]` |
| `Country[Country]` | `estimated_numbers[Country]` |
| `Country[Country]` | `reported_numbers[Country]` |
| `Country[Country]` | `incidence_per_1000_pop_at_risk[Country]` |

## Data Visualisation - Dashboard
<img width="1476" height="868" alt="DASHBOARD PAGE 1" src="https://github.com/user-attachments/assets/60bdd038-6878-4387-b462-ab8126afa952" />
<img width="1476" height="866" alt="DASHBOARD PAGE 2" src="https://github.com/user-attachments/assets/612136ec-d2de-4fce-b3c0-05b441b95a61" />

## Key Metrics and KPIs

| Metric / KPI | Type | Value | Description |
|---|---|---|---|
| Estimated Cases | KPI | 2 billion | Total malaria cases projected to have occurred globally between 2010 and 2017. The closest measure of true burden, and the basis for prioritising countries. |
| Estimated Deaths | KPI | 4 million | Total malaria deaths projected to have occurred globally between 2010 and 2017. Shows where lives are being lost. |
| Average Incidence | KPI | 109.19 per 1,000 people at risk | Average rate of new malaria cases among people living in at-risk areas. Measures risk per person and allows fair comparison across countries of different sizes. |
| Reporting Completeness | KPI | 37.39% | Reported cases as a share of estimated cases across all WHO regions combined, 2010-2017. Measures how well surveillance captures true cases. |
| Reported Cases | Metric | 666 million | Total malaria cases recorded by health systems globally between 2000 and 2017. Reflects detection and not true burden. |
| Reported Deaths | Metric | 2 million | Total malaria deaths recorded by health systems globally between 2000 and 2017. Likely an undercount. |
| WHO Regions | Metric | 6 | Number of WHO regions covered: Africa, Western Pacific, Eastern Mediterranean, South-East Asia, Europe and Americas. |
| Total Countries | Metric | 108 | Number of countries covered by the dataset. |

> **Note:** Reported numbers are cases and deaths that were recorded, but they do not capture every actual case. The estimated numbers fill this gap by modelling the cases and deaths likely to have occurred.


## Key insights


**Analytical safeguards**

- Estimated figures use the median, which resists the skew in modelled uncertainty ranges.
- Death rates and reporting completeness are limited to countries with more than 200,000 estimated cases, so a few events in a small country don't distort the rankings.
- Reporting completeness is only compared for 2010-2017, the years in which estimates and reported figures both exist.
- Rising reported cases are read alongside completeness, since better detection can look like growth in disease.

**Scope and limitations**

The data describes where and how much, not why. It contains no information on interventions, funding or health-system capacity, so trends should not be credited to any single programme. Estimates are modelled and carry uncertainty, so small gaps between neighbouring countries in a ranking should be read cautiously.
