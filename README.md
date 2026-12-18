# Has Alberta’s education spending kept pace with population growth?

## Abstract

After I adjusted for inflation, **spending per resident fell 14.6%** from 2018–19 to 2025–26. In current dollars, Alberta’s spending on schools and post-secondary education grew faster than its population. For schools, I tracked expenses per pupil and provincial allocations per pupil separately.

## Key findings

- Provincial education spending per resident rose **4.7% in current dollars** over those seven years. Consumer prices rose **22.5%**.
- Across the 79 Alberta school authorities I tracked in both years, expenses per pupil fell **1.3% after inflation** from 2023–24 to 2024–25. I excluded amortization.
- Alberta’s revised operating allocations per pupil rose **4.6% after inflation** from 2024–25 to 2025–26. I used each year’s list of school authorities and preliminary enrolment for 2025–26. [Allocation data and methods][methods]

## Introduction

Did Alberta’s education spending grow enough to cover both population growth and rising prices? I started with 2018–19, the last full fiscal year before the United Conservative Party took office. I counted every Albertan when I calculated provincial spending per resident. For the school comparisons, I counted only the pupils enrolled with the authorities whose finances I examined.

## Data sources

The Government of Alberta reports actual education expenses in its annual accounts. It cautions that changes in accounting policies limit comparisons across years. Statistics Canada publishes quarterly population estimates and the monthly consumer price index (CPI). [Alberta Annual Report 2025–26, p. 12][accounts] · [Audited statement, p. 26][operations] · [Quarterly population][quarterly-pop] · [Monthly CPI][monthly-cpi]

I included public, separate, francophone and charter school authorities and counted children in Early Childhood Services. I excluded the Lloydminster Public School Division and the Lloydminster Roman Catholic Separate School Division because their cross-border funding and enrolment may cover different populations. [Historical expenses and allocation inputs](budget_data/education_evidence.csv) · [79-authority calculation and inputs][cohort-data] · [Independent review of the 79 authorities][cohort-review]

## Statistical methods

For each fiscal year from April to March, I divided Alberta’s education expenses by its average population in April, July, October and the following January. To express spending in 2025 dollars, I multiplied the result by Alberta’s average CPI for calendar year 2025 and divided by its average CPI for the fiscal year. The CPI tracks prices consumers pay across the economy. School costs can change at a different rate. [Fiscal methods](docs/FISCAL_METHODS.md)

For each school year, I divided expenses excluding amortization or operating allocations by the number of pupils those amounts covered. I adjusted for inflation using Alberta’s average CPI from September to August. To calculate a percentage change, I divided the difference between the two amounts by the earlier amount and multiplied by 100. [Per-pupil methods][methods]

To calculate how much spending had to rise to maintain purchasing power per resident, I divided the final population by the initial population and did the same for the CPI. I multiplied the two ratios, subtracted one and multiplied by 100.

## Results

### Spending per resident

In current Canadian dollars, the Alberta government spent **$14.85 billion on education in 2018–19 and $18.20 billion in 2025–26**.

![In 2025 dollars, Alberta’s education spending per resident fell from $4,209 in 2018–19 to $3,597 in 2025–26, down 14.6% overall, and rose slightly in the latest year.](plots/education_expense_per_resident.png)

**Figure 1.** With Alberta’s fiscal-year population up 17.1% and consumer prices up 22.5%, spending in current dollars had to rise 43.45% to maintain purchasing power per resident from 2018–19 to 2025–26. [Provincial fiscal summary][accounts] · [Chart values and calculations (CSV)](budget_data/education_per_resident.csv) · [Download chart (SVG)](plots/education_expense_per_resident.svg)

Education spending fell from **$4,209 per resident in 2018–19 to $3,597 in 2025–26**, measured in 2025 dollars. Spending per resident rose 1.6% after inflation in the final year alone.

Statistics Canada tracks primary and secondary education separately. In 2025 dollars, spending per resident in Alberta fell from **$2,529 in reference year 2018** to a preliminary **$1,998 in 2025**. Statistics Canada includes both provincial and local governments and excludes fixed-asset purchases and depreciation. [Statistics Canada spending data][statcan-finance] · [Scope and fiscal-year convention][finance-notes]

### Population growth

![Alberta added 213,763 residents in the year to June 2024, the peak year, and a preliminary 76,419 in the year to June 2026. Net international migration contributed most to the peak.](plots/population_growth_components.png)

**Figure 2.** Alberta added **745,673 residents** between July 2019 and July 2026, including **388,206 residents** in the two years to July 2024. Net international migration accounted for **68.8%** of the two-year gain, net migration from other provinces accounted for **22.6%**, and births minus deaths accounted for **8.6%**. [Statistics Canada population release][population-release] · [Chart data][migration-data]

Across all Alberta school systems, September enrolment rose from **745,770 students in 2021 to a preliminary 836,301 in 2025**. The provincewide counts include more schools than the per-pupil comparisons. [Alberta student population, Tables 1–2][enrolment]

### Funding per pupil

School authorities reported lower expenses per pupil after inflation in each of the first two periods below. For 2023–24 and 2024–25, I compared the same 79 authorities, including the Edmonton School Division and the Edmonton Catholic Separate School Division. The province allocated more per pupil for operations in 2025–26. Four charter school authorities joined the list that year. The allocations alone cannot tell me how much those authorities spent.

| Measure | School years compared | Change after inflation |
|---|---|---:|
| School-authority expenses excluding amortization | 2018–19 to 2021–22 | −9.1% |
| Reported expenses excluding amortization, 79 continuing authorities | 2023–24 to 2024–25 | −1.3% |
| Revised provincial operating allocations using preliminary 2025–26 enrolment | 2024–25 to 2025–26 | +4.6% |

### School funding measures

In Budget 2026, the Alberta government proposed **$10.755 billion** for school operations in 2026–27, excluding child care. In current dollars, that proposal exceeded the government’s forecast for 2025–26 by **7.2%**. [Government announcement][announcement] · [Budget 2026, pp. 78–79][budget]

The Alberta Teachers’ Association’s provincial ranking used **school-board operating spending per student in 2022–23**. Statistics Canada reports that funding structures and fiscal periods vary by province. [ATA statement][ata] · [Statistics Canada comparability note][school-board-comparability]

Starting in 2025–26, the Alberta government uses weighted enrolment to calculate most school grants. It adds **30% of the current school year’s estimated enrolment and 70% of the following year’s projected enrolment**. [Calgary Board of Education, Appendix I][cbe] · [Alberta funding model][funding-model]

## Disclosures

I checked the evidence on December 1, 2026. I used AI assistance to organize and edit this report.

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
