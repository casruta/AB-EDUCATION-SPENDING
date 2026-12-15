# Has Alberta’s education spending kept pace with population growth?

## Abstract

Alberta’s education spending grew faster than its population between 2018–19 and 2025–26. Once we adjusted for inflation, however, **spending per resident fell 14.6%**. We compared provincial spending on schools and post-secondary education with population and prices for each fiscal year. For schools, we also measured how much authorities spent per pupil and how much the province allocated per pupil.

## Key findings

- Spending per resident rose **4.7% in current dollars** over the seven years.
- Across 79 school authorities, expenses per pupil excluding amortization fell **1.3% after inflation** from 2023–24 to 2024–25.
- Revised operating allocations per pupil rose **4.6% after inflation** from 2024–25 to 2025–26, using preliminary enrolment for 2025–26. [Allocation data and methods][methods]

## Introduction

Population growth and rising prices both affect how much a larger education budget can buy. We use 2018–19 as the baseline because it was the last full fiscal year before the United Conservative Party took office. The provincial comparison counts every resident. The school comparison counts only pupils enrolled in the authorities whose finances we measured.

## Data sources

Alberta’s annual report supplies provincial expenses. The province changed its accounting policies over the study period. Statistics Canada supplies the quarterly population estimates and the monthly consumer price index (CPI). [Alberta Annual Report 2025–26, p. 12][accounts] · [Audited statement, p. 26][operations] · [Quarterly population][quarterly-pop] · [Monthly CPI][monthly-cpi]

The per-pupil figures cover public, separate, francophone and charter authorities, including Early Childhood Services and excluding both Lloydminster boards. [Historical expenses and allocation inputs](budget_data/education_evidence.csv) · [79-authority calculation and inputs][cohort-data] · [Independent review of the 79 authorities][cohort-review]

## Statistical methods

We divided annual education expenses by the average of the four quarterly population estimates for each April–March fiscal year. To express the result in 2025 dollars, we multiplied it by the ratio of the 2025 average CPI to that fiscal year’s average CPI. This adjustment measures general purchasing power. [Fiscal methods](docs/FISCAL_METHODS.md)

For each school year we divided expenses or allocations by the corresponding enrolment and used the September–August CPI. We calculated each percentage change by dividing the difference between the two amounts by the earlier amount and multiplying by 100. [Per-pupil methods][methods]

To measure how much spending had to grow to maintain purchasing power per resident, we multiplied the population growth factor by the price growth factor. Each factor equals the final value divided by the initial value.

## Results

### Spending per resident

Alberta’s total reported education spending rose from **$14.85 billion in 2018–19 to $18.20 billion in 2025–26** in current Canadian dollars.

![In 2025 dollars, Alberta’s education spending per resident fell from $4,209 in 2018–19 to $3,597 in 2025–26, down 14.6% overall, and rose slightly in the latest year.](plots/education_expense_per_resident.png)

**Figure 1.** With Alberta’s fiscal-year population up 17.1% and consumer prices up 22.5%, spending in current dollars had to rise 43.45% to maintain purchasing power per resident from 2018–19 to 2025–26. [Provincial fiscal summary][accounts] · [Chart values and calculations (CSV)](budget_data/education_per_resident.csv) · [Download chart (SVG)](plots/education_expense_per_resident.svg)

Education spending fell from **$4,209 per resident in 2018–19 to $3,597 in 2025–26**, measured in 2025 dollars. Spending per resident rose 1.6% after inflation in the final year alone.

Statistics Canada’s narrower measure of primary and secondary education spending in Alberta fell from **$2,529 per resident in reference year 2018** to a preliminary **$1,998 in 2025**, in 2025 dollars. This measure covers provincial and local governments and excludes fixed-asset purchases and depreciation. [Statistics Canada spending data][statcan-finance] · [Scope and fiscal-year convention][finance-notes]

### Population growth

![Alberta added 213,763 residents in the year to June 2024, the peak year, and a preliminary 76,419 in the year to June 2026. Net international migration contributed most to the peak.](plots/population_growth_components.png)

**Figure 2.** Alberta added **745,673 residents** between July 2019 and July 2026, including **388,206 residents** in the two years to July 2024. Net international migration accounted for **68.8%** of the two-year gain, net migration from other provinces accounted for **22.6%**, and births minus deaths accounted for **8.6%**. [Statistics Canada population release][population-release] · [Chart data][migration-data]

Across all Alberta school systems, September enrolment rose from **745,770 students in 2021 to a preliminary 836,301 in 2025**. The provincewide counts include more schools than the per-pupil comparisons. [Alberta student population, Tables 1–2][enrolment]

### Funding per pupil

School authorities spent less per pupil after inflation in both expense comparisons. The final row shows the percentage change in the amount the province allocated for operations, which is a separate measure from what schools spent.

| Measure | School years compared | Change after inflation |
|---|---|---:|
| School-authority expenses excluding amortization | 2018–19 to 2021–22 | −9.1% |
| Reported expenses excluding amortization, 79 continuing authorities | 2023–24 to 2024–25 | −1.3% |
| Revised provincial operating allocations, preliminary later enrolment | 2024–25 to 2025–26 | +4.6% |

### School funding measures

Alberta’s Budget 2026 proposed **$10.755 billion** for school operations excluding child care. In current dollars this was **7.2%** above the prior-year forecast at the time of the budget. [Government announcement][announcement] · [Budget 2026, pp. 78–79][budget]

The Alberta Teachers’ Association’s provincial ranking used **school-board operating spending per student in 2022–23**. Statistics Canada reports that funding structures and fiscal periods vary by province. [ATA statement][ata] · [Statistics Canada comparability note][school-board-comparability]

Most grants use a weighted enrolment figure starting in 2025–26. The province adds **30% of the current school year’s estimated enrolment and 70% of the following year’s projected enrolment**. [Calgary Board of Education, Appendix I][cbe] · [Alberta funding model][funding-model]

## Reproducibility

Build the figures and data tables offline after installing the pinned packages. An explicit output directory also receives a copy of this README. [October report and supporting evidence][october-report]

```bash
python -m pip install -r requirements.txt -c constraints.txt
python -m unittest discover -v
python generate_all_charts.py --output-dir validation-output
```

Compare the generated charts and CSV files with the published values. See [AGENTS.md](AGENTS.md) for verification steps.

## Disclosures

The evidence check took place on December 1, 2026. We used AI assistance to organize and edit this report.

[accounts]: https://open.alberta.ca/dataset/7714457c-7527-443a-a7db-dd8c1c8ead86/resource/3d001693-e3c4-47ac-824c-604440df2eb0/download/goa-annual-report-2025-2026.pdf#page=14
[operations]: https://open.alberta.ca/dataset/7714457c-7527-443a-a7db-dd8c1c8ead86/resource/3d001693-e3c4-47ac-824c-604440df2eb0/download/goa-annual-report-2025-2026.pdf#page=28
[statcan-finance]: https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1010000501
[finance-notes]: https://www150.statcan.gc.ca/n1/daily-quotidien/261126/dq261126b-eng.htm
[population-release]: https://www150.statcan.gc.ca/n1/daily-quotidien/260923/dq260923a-eng.htm
[migration-data]: https://github.com/casruta/AB-Population-Increase-vs-Education-Spending/blob/a61ab886a14de3b63f3381af8e3226427a584cf6/docs/research/migration/annual-all-age.csv
[enrolment]: https://www.alberta.ca/student-population-statistics
[methods]: https://github.com/casruta/AB-Population-Increase-vs-Education-Spending/blob/a61ab886a14de3b63f3381af8e3226427a584cf6/docs/CURRENT_METHODS.md
[cohort-data]: https://github.com/casruta/AB-Population-Increase-vs-Education-Spending/blob/a61ab886a14de3b63f3381af8e3226427a584cf6/docs/research/refresh-finance/comparative79_reviewed_summary.json
[cohort-review]: https://github.com/casruta/AB-Population-Increase-vs-Education-Spending/blob/a61ab886a14de3b63f3381af8e3226427a584cf6/docs/research/refresh-finance/comparative79_review.md
[announcement]: https://www.alberta.ca/whats-new-this-school-year
[budget]: https://open.alberta.ca/dataset/3393a7b5-07bf-4b9f-8aaf-a6d89273297b/resource/58a8d024-398f-482e-b1c2-81a754a97253/download/budget-2026-fiscal-plan-2026-29.pdf#page=81
[ata]: https://teachers.ab.ca/news/alberta-student-funding-still-least-canada
[school-board-comparability]: https://www150.statcan.gc.ca/n1/daily-quotidien/260203/dq260203a-eng.htm
[cbe]: https://www.cbe.ab.ca/documents/85969496-9606-49d0-8b3b-5e69aa5e34c2/Financial-Results-2024-25.pdf?fingerprint=ppb20260507070721#page=20
[funding-model]: https://www.alberta.ca/k-to-12-education-funding-model
[quarterly-pop]: https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1710000901
[monthly-cpi]: https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1810000401
[october-report]: https://github.com/casruta/AB-Population-Increase-vs-Education-Spending/blob/a61ab886a14de3b63f3381af8e3226427a584cf6/README.md
