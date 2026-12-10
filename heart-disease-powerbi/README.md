# Heart Disease Analysis (Power BI)

An interactive Power BI report that explores which patient characteristics are linked to heart disease, using 303 patient records.

## Preview

![Report overview](screenshots/Overview.png)

## Questions

1. How common is heart disease in this dataset?
2. How does it differ by sex, age and chest pain type?
3. Which features are most strongly linked to it?

## Data

`Heart.csv` has 303 patients, 13 features and 1 target (`AHD`: Yes or No).

- The file uses semicolons as separators and writes missing values as `NA`.
- `Ca` has 4 missing values and `Thal` has 2. I kept them as blank (null). A value of 0 in `Ca` is real (no major vessels seen), so filling the gaps with 0 would be wrong.

## What I did

1. Cleaned the data in Power Query: semicolon separator, `NA` changed to null, index column removed, data types set.
2. Created three helper columns: a 1/0 disease flag (`HasDisease`), age groups (`AgeGroup`) and a readable sex label (`SexLabel`).
3. Wrote three DAX measures: `Patients`, `Patients With Disease` and `Disease Rate`.
4. Built charts for disease rate by age group, sex and chest pain type.
5. Added slicers so the report can be filtered by sex, age group and chest pain type.
6. Used the Key Influencers visual to rank the features linked to heart disease.

## Key findings

- 139 of 303 patients (45.9%) have heart disease.
- Men have a much higher rate than women: 55.3% against 25.8%.
- The rate rises with age, from 26.7% for patients under 40 (only 15 patients) to 58.2% for patients aged 60 and over.
- Patients with asymptomatic chest pain (no obvious chest pain) have the highest rate: 72.9%, across 144 patients.
- Filtered to men aged 60 and over, the rate is 75.0% (52 patients).

<!-- Optional: add one finding from the Key Influencers page here, in your own words. -->

## Interactive filtering

The slicers update every chart and card at the same time. This view is filtered to men aged 60 and over:

![Filtered to men aged 60 and over](screenshots/overview_male_60plus.png)

Filtering also makes groups very small. For example, there are only 5 women under 40. A rate based on so few patients is not reliable, so the report shows the patient count next to each rate.

## Key influencers

![Key influencers](screenshots/key_influencers.png)

The Key Influencers visual ranks which features go with a higher chance of heart disease. It shows patterns in this dataset. It does not show causes.

## Limitations

- The dataset is small, and filtered groups can be very small.
- The report shows patterns, not causes.
- This is a learning project and must not be used for real medical decisions.

## Related project

I also built a logistic regression model on the same data in Python. It reached about 87% accuracy on 61 unseen patients and found 26 of the 28 patients with heart disease.

## Files

| File | Description |
|---|---|
| `heart_disease_analysis.pbix` | The Power BI report (opens in Power BI Desktop on Windows) |
| `heart_disease_report.pdf` | The report as a PDF, for viewing without Power BI |
| `data/Heart.csv` | The data |
| `screenshots/` | Images of the report |

## How to open the report

1. Install Power BI Desktop (free, Windows only).
2. Download `heart_disease_analysis.pbix` and open it.
3. If Power BI cannot find the data, click **Transform data**, then **Data source settings**, and point it to `data/Heart.csv`.

## Tools

Power BI Desktop, Power Query, DAX

## Author

Kefentse Malatji
