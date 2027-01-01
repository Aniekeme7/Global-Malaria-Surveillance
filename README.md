# Beyond the Case Count: Burden, Risk and Surveillance Gaps in Global Malaria

## 🔗 Introduction

Malaria is preventable and curable, yet it remains one of the world's leading infectious disease threats. The WHO estimated 228 million cases and 405,000 deaths worldwide in 2018. Children under 5 account for 67% of those deaths, and the WHO African Region carries a disproportionate share of the burden: 93% of cases and 94% of deaths.

Malaria data is hard to interpret, because three questions are easily confused:

- **How many cases are health systems recording?**  
  Reported counts depend on testing, access to care and reporting capacity, so they are a measure of detection and not of disease.
  
- **How many cases are likely occurring?**   
  Modelled estimates correct for under-reporting and give the best available picture of true burden, with stated uncertainty.

- **How likely is an individual to be infected?**  
  Incidence per 1,000 people at risk adjusts for population size, so countries of very different sizes can be compared fairly.

Reading only one of these can lead to poor decisions. Case counts alone favour large countries, incidence alone hides where most people are affected, and reported counts alone mistake better surveillance for a worsening epidemic. This project brings all three together.

## 🔗 Project Aim

To give global and country-level decision-makers one evidence base for deciding where malaria resources, prevention and surveillance investment will have the greatest effect.

**Objectives**

1. Identify where malaria cases and deaths are concentrated, by country and WHO region.
2. Measure individual risk by identifying high-incidence countries that rankings by case count overlook.
3. Determine whether cases and deaths are falling, and whether deaths are falling faster than cases.
4. Find countries where deaths are high relative to cases, which can point to weaknesses in diagnosis and treatment.
5. Measure what share of estimated cases is being detected, and find the countries with the weakest reporting.
6. Translate findings into stakeholder-specific recommendations.

## 🔗 The Dataset
The datasets were sourced from Kaggle.
The analysis draws on three datasets covering 108 countries across 6 WHO regions. 

| Dataset | Rows | Measures | Coverage |
|---|---|---|---|
| `reported_numbers.csv` | 1944 | Cases and deaths recorded by health systems | 2000-2017 |
| `estimated_numbers.csv` | 856 | Modelled cases and deaths (median, minimum, maximum) | 2010-2017 |
| `incidence_per_1000_pop_at_risk.csv` | 2033 | New cases per 1,000 people living in at-risk areas | 2000 -2018 |


## 🔗 Tools Used
Power BI and Excel

## 🔗 Data Cleaning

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


## 🔗 Analysis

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

## 🔗 Data Visualisation - Dashboard
The dashboard has 2 pages with slicers for Year and Region. Open .... in Power BI Desktop to explore it.

<img width="1476" height="868" alt="DASHBOARD PAGE 1" src="https://github.com/user-attachments/assets/60bdd038-6878-4387-b462-ab8126afa952" />
<img width="1476" height="866" alt="DASHBOARD PAGE 2" src="https://github.com/user-attachments/assets/612136ec-d2de-4fce-b3c0-05b441b95a61" />

## 🔗 Key Metrics and KPIs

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


## 🔗 Key insights
### 1.  Which WHO regions carry the greatest share of the global malaria burden?
<img width="380" height="233" alt="global share by region" src="https://github.com/user-attachments/assets/f0427b1f-884d-4012-8755-9dfd4d47e42c" />

This chart reveals that the Africa region harbors almost 90% of the global burden of malaria. This portrays that a region may be susceptible to higher cases of malaria due to its climate. The next region with the highest burden after Africa is South-East Asia with only 7% of the global malaria burden.

This insight directs global stakeholders to focus most of their resources to the African regions as a reduction in malaria cases in this region will significantly reduce the global malaria burden. This is crucial because if ignored, global programmes and resources will be directed towards the wrong regions. With this information, most of the global resources will be directed towards Africa while a targeted elimination approach will be for low burden regions.

### 2.  Which countries carry the greatest share of the global malaria burden?
<img width="380" height="235" alt="global share by country" src="https://github.com/user-attachments/assets/78e3b914-a00d-4323-bf5e-874d2cfa44ff" />

This shows the countries that have the highest burden of malaria cases in the world. Nigeria has the highest global burden at 26%. It has more than twice the burden share of the next country which is Democratic Republic of Congo at 11%. This is relevant because it shows both countries handle a third of the global malaria burden.

This gives more nuanced information than the region's chart because it points directly to the most burdened countries. Also, it highlights that even though India is not in Africa, its global burden share is very high.

This insight is important because it shows global stakeholders the exact countries in Africa where resources should be directed and in what proportions. It shows national stakeholders where their countries rank in the contribution to the global burden and informs them on the urgency and impact required to control and eradicate malaria in their countries. This way, limited resources are not thinly spread across countries where there might be little impact. Hence resources such as, fundings, preventive and treatment supplies must be prioritized in these high burden countries.

### 3. Are malaria cases and deaths rising or falling?
<img width="497" height="284" alt="fall of cases and deaths" src="https://github.com/user-attachments/assets/2f212e4f-393b-4d8d-94f1-074612333133" />

This chart aims to show if malaria cases and deaths are being controlled over the years between 2010 and 2017. Malaria cases decreased from 239million to 219million while malaria deaths decreased from 607,000 to 435,000. This shows that deaths dropped faster than cases suggesting that there has been improvements in treatment.

This shows that efforts and resources designed towards eradicating malaria are working albeit slower when compared to the treatment efforts. The resources directed towards treatment must be sustained while eradication and prevention efforts must be reinforced to boost a reduction in cases.

### 4. In which countries is a person most likely to get malaria?
<img width="338" height="213" alt="highest risk per person" src="https://github.com/user-attachments/assets/8d6c672d-9ebb-431d-822d-bca460a77831" />

This chart shows how likely a person will get infected with malaria in a country. While a country may have a very high global malaria burden, based on their population, the risk per person might be low. This chart shows the average incidence per 1000 people at risk. Burkina Faso has the highest risk of infection with 505 episodes of infection per 1000 people, which translates to one case for 2 persons at risk. Togo, which is the 10th country with the highest risk at 384 cases per 1000 people, which is one case per 2.6 people at risk.

This is important because it highlights countries with high risk but low burden, which may otherwise be overlooked. It also informs stakeholders that prevention strategies must be boosted in these countries where the average person is at higher risk.

### 5. Which countries combine high burden with high risk per person?
<img width="172" height="325" alt="high burden with rising trends" src="https://github.com/user-attachments/assets/65ac8960-dcf3-428d-9e65-08a7f286a2f8" />

This chart captures the countries with a high global burden yet still have high risk. The bubble size shows the number of deaths and the pink bubbles show countries in the Africa region. It is obvious that African countries have the highest burden, high risk and highest number of deaths. There are certain African countries that are outliers such as Algeria, Eritrea, Eswatini, Cabo Verde and South Africa.

This insight is important so that these countries requiring the most attention are not ignored. Resources must first be directed to these countries to reduce the cases and death occurrences.

### 6. In which countries are people most likely to die once infected?
<img width="441" height="206" alt="deaths per 1000" src="https://github.com/user-attachments/assets/c0eb30e3-b619-4f45-8eae-23a7ed5fa9c3" />

This chart shows the countries with the highest number of deaths per 1000 malaria cases. It shows how often a person dies once infected with malaria in a country. However, this was streamlined to only countries with over 200,000 estimated cases to avoid inflated results in countries with low number of cases.

This insight is important because it shows that even though a country may have a low/modest global burden, it may have higher incidences of deaths when compared to countries with higher global burden.
The stakeholders must deploy strategies such as early diagnosis and treatment access to reduce death occurrences.

### 7.  Where are the most lives being lost to malaria?
<img width="505" height="241" alt="countries with highest deaths" src="https://github.com/user-attachments/assets/48f04ea3-0972-4410-8b0b-7d80076a36f7" />

This shows countries with the highest number of deaths between 2010 and 2017. Here, it is observed that countries with the highest global burden appear here. This is due to the high number of cases they deal with, resulting in a higher possibility of high death rates.

This is crucial because it shows where most lives are lost due to malaria. It shows where resources can be deployed to ensure more lives are saved. These countries with high death rates must be top priority for treatment supplies and health worker support.

### 8.  Where are malaria cases most likely to go undetected?
<img width="469" height="220" alt="lowest reporting" src="https://github.com/user-attachments/assets/51495de9-db77-407a-b9fa-2ef03a6ce95c" />

This chart shows the countries with the lowest reporting completeness in Africa. Again, this chart shows countries with over 200,000 malaria cases to avoid inflated and inaccurate results.

It shows where cases go undetected. Gabon is the country with the lowest reporting completeness at 6.8%, closely followed by Mauritania and Cameroon at 7.7% each. Nigeria combines the largest share of cases, the most deaths and under 8% detection.
This is important to highlight if not, decisions will be made from numbers that do not capture even 10% of the actual cases. Also, there is the risk of the burden being understated and progress not being properly measured.

The stakeholders in these countries must ensure that their actual numbers are reported by setting up funding for surveillance. This enables the global stakeholders to accurately forecast the burden they are handling and if their efforts are producing declining trends.

### 9. Is malaria detection improving over time?
<img width="466" height="219" alt="reporting completeness" src="https://github.com/user-attachments/assets/9a257a07-b5fb-438d-97ce-93cad9306a2f" />

This chart shows that global detection improves every year from 2010 to 2017. In 8 years, the reporting completeness grew from about 10% to 55%. 

This insight is important to highlight so that improved reporting is not misunderstood as more cases. As reporting improves, there will be more records of malaria cases, this must not be confused as an increase in cases when it is as a result of better detection and documentation.
The stakeholders must invest more in surveillance and also investigate why progress slowed in the last year.

## 🔗 Recommendations
### 1. Focus resources on the highest-burden countries
   
- Africa carries 89% of estimated cases, and Nigeria and DRC alone hold about a third of the global burden. 
- Global agencies and funders should allocate funding in proportion to burden share. 
- National ministries of health should set national targets and coordinate the response. 
- Implementers and health workers should deliver prevention and treatment supplies.
### 2. Strengthen prevention where risk per person is highest
- Some countries, such as Burkina Faso, have a high risk per person but a modest total burden, so they are easy to overlook. 
- Global agencies and funders should pay for bed nets and preventive treatment in high-incidence countries, not only large ones. 
- Ministries of health should expand coverage in high-risk areas. 
- Implementers should distribute nets and run community campaigns.
### 3. Reduce deaths through early diagnosis and treatment
- Deaths fell faster than cases between 2010 and 2017, but some countries still have high death rates once infected. 
- Global agencies and funders should supply diagnostics and treatment drugs. 
- Ministries of health should improve access to care and referral systems. 
- Implementers and health workers should test and treat early and train more staff.
### 4. Close the surveillance gap
- Reporting completeness is only 37.39% globally, and Nigeria is under 8%, so decisions risk resting on a small share of actual cases. 
- Global agencies and funders should fund surveillance systems. 
- Ministries of health should make timely case reporting a requirement. 
- Implementers and health workers should record and submit every case




**Analytical safeguards**

- Estimated figures use the median, which resists the skew in modelled uncertainty ranges.
- Death rates and reporting completeness are limited to countries with more than 200,000 estimated cases, so a few events in a small country don't distort the rankings.
- Reporting completeness is only compared for 2010-2017, the years in which estimates and reported figures both exist.
- Rising reported cases are read alongside completeness, since better detection can look like growth in disease.

**Scope and limitations**

The data describes where and how much, not why. It contains no information on interventions, funding or health-system capacity, so trends should not be credited to any single programme. Estimates are modelled and carry uncertainty, so small gaps between neighbouring countries in a ranking should be read cautiously.
