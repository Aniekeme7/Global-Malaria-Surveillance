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

## Project Description

**Data**

The analysis draws on three datasets covering 108 countries across 6 WHO regions. 

| Dataset | Measures | Coverage |
|---|---|---|
| `reported_numbers.csv` | Cases and deaths recorded by health systems | 2000-2017 |
| `estimated_numbers.csv` | Modelled cases and deaths (median, minimum, maximum) | 2010-2017 |
| `incidence_per_1000_pop_at_risk.csv` | New cases per 1,000 people living in at-risk areas | 2000 -2018 |


## Tools Used
Power BI and Excel

## Data Cleaning

Data cleaning was done in Excel Power Query.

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

## Analysis

### Measures (DAX)

| Measure | DAX |
|---|---|
| Estimated Cases | `SUM(estimated_numbers[No. of cases_median])` |
| Estimated Deaths | `SUM(estimated_numbers[No. of deaths_median])` |
| Reported Cases | `SUM(reported_numbers[No. of cases])` |
| Reported Deaths | `SUM(reported_numbers[No. of deaths])` |
| Global Share of Burden | `DIVIDE([Estimated Cases], CALCULATE([Estimated Cases], REMOVEFILTERS(estimated_numbers[Country], estimated_numbers[WHO Region])))` |
| Deaths per 1000 Cases | `DIVIDE([Estimated Deaths], [Estimated Cases]) * 1000` |
| Average Incidence | `AVERAGE(incidence_per_1000_pop_at_risk[Incidence_per_1000])` |
| Reporting Completeness | `DIVIDE([Reported Cases], [Estimated Cases])` |


### Data Modelling

Two lookup (dimension) tables were created so that one set of filters can work across all three data tables, which cover different time spans.

| Table | Contents | Purpose |
|---|---|---|
| `Year` | Distinct years from all three tables | One year slicer filters every table |
| `Country` | Distinct countries from all three tables, with their WHO regions | One country and region filter works across every table |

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

## Data Visualization


## Key insights



### Notes
- Estimated measures use the median columns, which resist the skew in modelled uncertainty ranges.
- Reporting completeness is only meaningful for 2010-2017, when both reported and estimated figures exist.
- Deaths per 1,000 cases and reporting completeness are limited in the visuals to countries with more than 200,000 estimated cases.

**Analytical safeguards**

- Estimated figures use the median, which resists the skew in modelled uncertainty ranges.
- Death rates and reporting completeness are limited to countries with more than 200,000 estimated cases, so a few events in a small country don't distort the rankings.
- Reporting completeness is only compared for 2010-2017, the years in which estimates and reported figures both exist.
- Rising reported cases are read alongside completeness, since better detection can look like growth in disease.

**Scope and limitations**

The data describes where and how much, not why. It contains no information on interventions, funding or health-system capacity, so trends should not be credited to any single programme. Estimates are modelled and carry uncertainty, so small gaps between neighbouring countries in a ranking should be read cautiously.
