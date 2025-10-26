# Global Childhood Vaccination Coverage Analysis

## 1. Project Overview and Objective

This project employs a robust Extract, Transform, Load (**ETL**) methodology to process and analyse global childhood vaccination coverage data sourced from **Our World in Data**. The primary objective is to transform disparate raw data into a clean, enriched dataset suitable for longitudinal public health analysis. This process enables the derivation of key performance indicators (KPIs) such as average coverage rates and the percentage of unvaccinated children, which are critical for informing global immunization strategies.

***

## 2. Extract and Load (E-L) Methodology

The extraction phase involved consolidating two primary data sources to ensure a complete and up-to-date longitudinal record of global vaccination data:

* **Initial Data Load:** The main historical dataset (`raw_data.csv`) was loaded.
* **Incremental Update:** A separate, smaller subset representing the most recent year of data was loaded.

These two datasets were then combined (**merged**) to create a single, validated dataset of 9,248 observations, which was saved as `validated_full.csv` for the subsequent transformation phase.

***

## 3. Data Transformation and Cleansing (T)

The transformation process addressed data quality issues, ensured feature usability, and enriched the dataset with crucial analytical variables.

### 3.1. Data Cleansing and Renaming
To enhance usability and adherence to modern data standards, the descriptive column names were converted to **snake\_case** and then mapped to standardized, unambiguous three-to-four letter codes Diphtheria, Tetanus, and Pertussis vaccine becomes `dtp3`.

| Original Metric | Code | Description |
| :--- | :--- | :--- |
| Hepatitis B (3 doses) | `hepB3` | Share of one-year-olds with three doses of the hepatitis B vaccine |
| Measles (1 dose) | `mcv1` | Share of one-year-olds with one dose of the measles vaccine |
| Polio (3 doses) | `pol3` | Share of one-year-olds with three doses of the polio vaccine |
| Diphtheria, Tetanus, Pertussis (3 doses) | `dtp3` | Share of one-year-olds with three doses of the DTP vaccine |

### 3.2. Missing Value Imputation
Significant missingness was identified in several columns, notably `rotac` (Rotavirus) with 7,510 missing values and `ipv1` (Inactivated Polio Vaccine) with 7,181 missing values.

The strategy adopted was **median imputation**: all missing numeric values across the vaccine coverage columns were filled with the **median** value of their respective columns. This method was selected to maintain the original distribution's central tendency while ensuring the dataset was complete for statistical modeling.

### 3.3. Feature Engineering and Enrichment
Two key composite variables and a categorical feature were engineered to facilitate high-level analysis:

1.  **`average_coverage`**: The row-wise mean of all nine individual vaccine coverage percentages. This serves as a composite health metric for immunization performance.
2.  **`unvaccinated_percent`**: Derived as **(100 - `average_coverage`)**. This metric represents the average percentage of one-year-olds who lack coverage from the measured vaccines in a given year/country.
3.  **`coverage_tier`**: A categorical variable created by binning the `average_coverage` into four quartiles: **Very Low (0-50%)**, **Low (51-75%)**, **Medium (76-90%)**, and **High (91-100%)**.

***

## 4. Descriptive Statistics and Distribution Analysis

A summary of the engineered features, based on 9,248 country-year observations, provides insight into the global distribution of vaccine coverage:

| Statistic | `average_coverage` (%) | `unvaccinated_percent` (%) |
| :--- | :--- | :--- |
| **Count** | 9,248 | 9,248 |
| **Mean** | $\approx$ 81.03 | $\approx$ 18.97 |
| **Standard Deviation** | 11.65 | 11.65 |
| **Min** | 37.00 | 1.00 |
| **25% Quartile** | 74.78 | 10.00 |
| **Median (50% Quartile)** | 84.56 | 15.44 |
| **75% Quartile** | 90.00 | 25.22 |
| **Max** | 99.00 | 63.00 |

### 4.1. Plot: Distribution of Average Vaccination Coverage
The following histogram illustrates the distribution of the `average_coverage` metric across all country-year observations: 
The visual analysis of the distribution confirms a strong **positive skew** towards high coverage:

![alt text](ET_Exam_MitchelleMoraa_786/1.jpg)

* **High Coverage Dominance:** The **High** coverage tier (91-100%) accounts for over **82%** of all 9,248 records. This signifies a substantial global public health success in achieving and maintaining high routine immunization rates.
* **Medium Coverage:** Approximately **17%** of observations fall within the **Medium** tier (76-90%). These regions represent targets for moderate intervention to push coverage into the High tier.
* **Low Coverage Outliers:** The **Low** coverage tier (51-75%) is a significant outlier, representing less than 0.1% of observations (only 6 records). This underscores potential inequalities and extremely low vaccination pockets that require urgent, targeted humanitarian and medical focus.

***

## 5. Key Longitudinal Insights

The longitudinal trend analysis reveals critical phases in global immunization efforts:

| Period | Trend | Main Drivers/Context | Implications |
| :--- | :--- | :--- | :--- |
| **1980–1990** | **Rapid Increase** | Driven by the WHO Expanded Program on Immunization (EPI) and aggressive global immunization drives. | Proved the efficacy of global, coordinated public health initiatives. |
| **2005–2020** | **Plateau** | Coverage growth stalled due to the difficulty of reaching the final **"hard-to-reach"** populations and rising issues of vaccine hesitancy. | Highlighted the transition from supply-side to demand-side challenges in immunization. |
| **2020–2021** | **Sharp Dip** | Direct consequence of COVID-19 pandemic disruptions, diverting resources and interrupting routine health services globally. | Emphasized the critical need for resilient, crisis-proof health systems. |
| **2022–2025** | **Recovery** | Characterized by catch-up immunization campaigns aiming to restore pre-pandemic coverage levels. | Future efforts must prioritize **equity** by focusing on fragile and low-income regions to prevent future health crises. |

![alt text](ET_Exam_MitchelleMoraa_786/2.jpg)