# Beyond the Pandemic
## Economic Resilience Analytics Across India and Selected European Economies

A comparative economic analytics project examining the recovery and resilience of India and selected European economies following the COVID-19 shock.

**Study period:** 2019–2024  
**Geographic coverage:** India, Germany, France, Ireland, Netherlands, Spain, and the European Union  
**Tools:** Python, Pandas, Excel, Power BI

---

## Project Overview

The COVID-19 pandemic created a major economic shock across the world. However, the recovery that followed was not uniform across countries.

This project examines how economic performance, labour-market conditions, inflation, public debt, foreign investment, and trade integration evolved across selected economies from 2019 to 2024.

The objective is to provide a multidimensional view of economic resilience and translate the findings into practical considerations for business decision-makers.

The project uses descriptive analytics and comparative evidence. It does not attempt to establish causation or forecast future economic outcomes.

## Business Problem

Businesses evaluating international markets need to understand more than headline GDP growth.

An economy may experience strong output growth while facing persistent unemployment, inflationary pressure, fiscal challenges, or external exposure.

The business problem addressed by this project is:

**How did economic recovery differ across the selected economies after the pandemic, and what should business decision-makers consider when assessing their economic resilience and operating environment?**

## Objectives

- Compare the severity of the 2020 economic shock.
- Examine annual growth and recovery trajectories from 2019 to 2024.
- Assess changes in real GDP per capita using a 2019 baseline index.
- Compare unemployment and inflation conditions.
- Examine public debt, FDI, trade openness, and trade balance.
- Identify differences in economic resilience across the selected economies.
- Translate analytical findings into business-oriented insights.

## Research Questions

1. How severe was the initial economic contraction in 2020?
2. How did growth and recovery evolve through 2024?
3. Which economies had returned above their 2019 real GDP per capita baseline?
4. How did unemployment and inflation vary across the comparison group?
5. How did fiscal conditions and external integration differ?
6. What can a multidimensional comparison reveal for business monitoring and market assessment?

## Economies and Dataset

The analysis includes six economies and one regional benchmark:

| Geography | Role |
|---|---|
| India | Country comparison |
| Germany | Country comparison |
| France | Country comparison |
| Ireland | Country comparison |
| Netherlands | Country comparison |
| Spain | Country comparison |
| European Union | Regional benchmark |

The dataset contains annual observations from 2019 through 2024.

**Expected analytical panel:** 42 economy-year rows.

## Indicators

The project examines the following indicators:

- Real GDP growth
- Real GDP per capita PPP index (2019 = 100)
- Unemployment rate
- Inflation rate
- General government gross debt (% of GDP)
- Foreign direct investment, net inflows (% of GDP)
- Trade openness (% of GDP)
- Trade balance (% of GDP)
- Real GDP per capita PPP

## Data Sources

The primary macroeconomic source is the **International Monetary Fund (IMF) World Economic Outlook, April 2026 vintage**.

Selected trade and foreign investment indicators were incorporated from the **World Bank World Development Indicators (WDI)**.

The project’s Data Source Documentation provides indicator definitions, source details, calculation methods, data coverage, and limitations.

## Methodology

The project followed an end-to-end analytics workflow:

1. **Data collection** — obtain annual macroeconomic indicators from IMF WEO and selected World Bank WDI indicators.
2. **Data preparation** — standardize geography and year fields, align indicators, and prepare the economy-year dataset.
3. **Data validation** — check panel structure, numeric fields, and missing observations.
4. **Feature creation** — derive the real GDP per capita PPP index using 2019 as the baseline.
5. **Exploratory analysis** — examine trends, descriptive statistics, endpoint changes, and selected correlations.
6. **Business interpretation** — identify economic patterns and translate them into market-monitoring implications.
7. **Visualization** — communicate the results through Excel analysis and an interactive Power BI report.

The analysis is descriptive. Correlation is not interpreted as causation, and no single indicator is treated as a complete measure of resilience.

## Key Findings

- The initial pandemic shock differed substantially across the selected economies.
- Recovery trajectories varied, and the 2024 endpoint alone does not capture the full recovery path.
- Real GDP per capita PPP provides an additional perspective beyond aggregate GDP growth.
- Labour-market outcomes and inflation pressures differed across economies.
- Public debt and external integration provide important context but should not be interpreted independently.
- Ireland’s headline GDP measures require particular care because multinational enterprise activity can strongly influence reported GDP.
- The finalized analysis found a weak negative association between the recovery measure and unemployment (approximately **r = −0.31**). This is a descriptive relationship and does not establish causation.
- Economic resilience is multidimensional; the evidence supports comparative profiles rather than a single predetermined winner.

## Dashboard Preview

### Power BI Dashboard

![Power BI Dashboard Executive Overview ](Dashboard_Screenshots/Executive_Overview.png)
![Power BI Dashboard Economic Resilience](Dashboard_Screenshots/Economic_Resilience.png)
![Power BI Dashboard Business Environment](Dashboard_Screenshots/Business_Environment.png)

The Power BI report includes interactive country and year filters and three analytical pages:

- Executive Overview
- Economic Resilience
- Business Environment

### Excel Dashboard

![Excel Dashboard](02_Excel_Analysis.xlsx)

The Excel workbook includes a summary dashboard, exploratory trend charts, and pivot-table analysis.


## Project Structure

```text
beyond-the-pandemic-economic-resilience/
│
├── 01_Python_Analysis/
│   └── economic_resilience_analysis.ipynb
│
├── 02_Excel_Analysis/
│   └── Beyond_the_Pandemic_Economic_Resilience_Analytics.xlsx
│
├── 03_PowerBI_Dashboard/
│   └── Project_3_Economic_Resilience_Analytics.pbix
│
├── 04_Presentation/
│   └── Economic_Resilience_Presentation.pptx
│
├── 05_Case_Study/
│   └── Key_Business_Findings.docx
│
├── 06_Data_Documentation/
│   └── Data_Source_Documentation.docx
│
├── 07_Dashboard_Screenshots/
│   ├── powerbi_dashboard.png
│   └── excel_dashboard.png
│
└── README.md
```

*The structure and filenames above are suggested repository names. Update them to match the final files you upload.*

## Tools and Technologies

- **Python** — analytical workflow
- **Pandas** — data preparation and analysis
- **Excel** — exploratory analysis, pivot tables, and dashboard
- **Power BI** — interactive report and business visualization
- **GitHub** — project documentation and portfolio publication

## Limitations

- The study covers six years and does not represent a complete long-term economic cycle.
- IMF and World Bank historical data may be revised.
- Some indicators may have incomplete coverage.
- European Union aggregate data is not directly equivalent to an individual country.
- Ireland’s GDP can be strongly influenced by multinational activity.
- Trade openness indicates integration as well as potential external exposure.
- Descriptive correlations do not establish causal relationships.
- The project does not forecast future economic performance or produce a single composite resilience ranking.

## How to Explore the Project

1. Review the Key Business Findings document for the project story and business implications.
2. Open the Python notebook to inspect the analytical workflow.
3. Explore the Excel workbook for exploratory analysis and summary metrics.
4. Open the Power BI file to interact with the report and filters.
5. Review the presentation for a concise executive summary of the findings.

## Conclusion

The project demonstrates an end-to-end business analytics workflow: collecting and preparing economic data, validating a structured dataset, conducting exploratory analysis, building dashboards, and communicating findings in a business-oriented format.

The central conclusion is that economic resilience should be assessed across multiple dimensions rather than through a single headline indicator.

---

**Project:** Beyond the Pandemic — Economic Resilience Analytics Across India and Selected European Economies  
**Period:** 2019–2024  
**Analysis type:** Descriptive and comparative business analytics
