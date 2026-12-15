# How did Alberta’s education spending per resident change from 2018–19 to 2025–26?

## Executive summary

Per resident, Alberta spent **4.7% more in current dollars and 14.6% less after inflation** on schools and post-secondary education in 2025–26 than in 2018–19. Changes in provincial accounting policies limit comparisons across fiscal years.

Alberta’s total reported education spending rose from **$14.85 billion in 2018–19 to $18.20 billion in 2025–26** in current Canadian dollars. The baseline was the last full fiscal year before the United Conservative Party (UCP) took office. The evidence check took place on December 1, 2026. [Alberta Annual Report 2025–26, p. 12][accounts] · [Audited statement, p. 26][operations]

Revised provincial school operating allocations rose **4.6% per pupil after inflation** from 2024–25 to 2025–26, using preliminary enrolment for 2025–26. These figures show what the province allocated. Actual spending per pupil requires financial statements and enrolment counts for the same school authorities. [Allocation data and methods][methods]

## How did population growth and inflation affect the spending comparison?

![In 2025 dollars, Alberta’s education spending per resident fell from $4,209 in 2018–19 to $3,597 in 2025–26, down 14.6% overall, and rose slightly in the latest year.](plots/education_expense_per_resident.png)

With Alberta’s fiscal-year population up 17.1% and consumer prices up 22.5%, spending in current dollars had to rise 43.45% to maintain purchasing power per resident from 2018–19 to 2025–26.

Education spending fell from **$4,209 per resident in 2018–19 to $3,597 in 2025–26**, measured in 2025 dollars. Spending per resident rose 1.6% after inflation in the final year alone. The province cautions that its historical figures are “not strictly comparable due to numerous accounting policy changes over time.” [Provincial fiscal summary][accounts] · [Chart values and calculations (CSV)](budget_data/education_per_resident.csv) · [Download chart (SVG)](plots/education_expense_per_resident.svg)

Statistics Canada’s narrower measure of primary and secondary education spending in Alberta fell from **$2,529 per resident in reference year 2018** to a preliminary **$1,998 in 2025**, in 2025 dollars. This measure covers provincial and local governments and excludes fixed-asset purchases and depreciation. [Statistics Canada spending data][statcan-finance] · [Scope and fiscal-year convention][finance-notes]

## How much did Alberta’s population grow?

![Alberta added 213,763 residents in the year to June 2024, the peak year, and a preliminary 76,419 in the year to June 2026. Net international migration contributed most to the peak.](plots/population_growth_components.png)

Alberta added **745,673 residents** between July 2019 and July 2026, including **388,206 residents** in the two years to July 2024. Net international migration accounted for **68.8%** of the two-year gain, net migration from other provinces accounted for **22.6%**, and births minus deaths accounted for **8.6%**. [Statistics Canada population release][population-release] · [Chart data][migration-data]

Across all Alberta school systems, September enrolment rose from **745,770 students in 2021 to a preliminary 836,301 in 2025**. The provincewide counts include more schools than the per-pupil comparisons. [Alberta student population, Tables 1–2][enrolment]

## How did spending and allocations per pupil change?

After inflation, expenses per pupil excluding amortization fell 9.1% from 2018–19 to 2021–22 and 1.3% across 79 continuing authorities from 2023–24 to 2024–25.

The 4.6% rise per pupil after inflation from 2024–25 to 2025–26 concerns revised operating allocations only.

| Measure | School years compared | Change after inflation |
|---|---|---:|
| School-authority expenses excluding amortization | 2018–19 to 2021–22 | −9.1% |
| Reported expenses excluding amortization, 79 continuing authorities | 2023–24 to 2024–25 | −1.3% |
| Revised provincial operating allocations, preliminary later enrolment | 2024–25 to 2025–26 | +4.6% |

Restated financial statements and changes in coverage limit comparisons across school years. The per-pupil figures cover public, separate, francophone and charter authorities, including Early Childhood Services and excluding both Lloydminster boards. [Historical expenses and allocation inputs](budget_data/education_evidence.csv) · [79-authority calculation and inputs][cohort-data] · [Independent review of the 79 authorities][cohort-review]

## What evidence supports public claims about school funding?

- Alberta’s claim of “record investment in education” refers to a plan for school operations excluding child care. Budget 2026 proposed **$10.755 billion**, **7.2%** above the prior-year forecast in current dollars when the province tabled the budget. Full-year 2026–27 actual spending and inflation-adjusted expense per pupil are pending. [Government announcement][announcement] · [Budget 2026, pp. 78–79][budget]
- The Alberta Teachers’ Association based its “bottom of the national list for per-student funding” claim on **2022–23 school-board operating spending per student**. A more recent ranking needs spending and enrolment figures that cover the same public schools in each province, a common reference year and consistent treatment of capital. Statistics Canada says funding structures and fiscal periods differ across provinces. Some of Newfoundland and Labrador’s 2023–24 school-board data are estimates. [ATA statement][ata] · [Statistics Canada comparability note][school-board-comparability]
- The Calgary Board of Education says the old grant formula “causes funded enrolment to lag actual enrolment for growing school divisions.” Starting in 2025–26, most grants use **30% of the current school year’s enrolment estimate and 70% of the next school year’s projected enrolment**. The Calgary board reported a modest effect on its finances after a separate growth grant ended. Publishing actual enrolment, funded enrolment and the dates of funding adjustments for each board would show where gaps persist. [Calgary Board of Education, Appendix I][cbe] · [Alberta funding model][funding-model]

## Sources and reproduction

The spending chart matches population and prices to Alberta’s April–March fiscal year to compare spending per resident in 2025 dollars. The [current fiscal methodology](docs/FISCAL_METHODS.md) uses a four-quarter population average and monthly consumer price index (CPI) data from Statistics Canada. The per-pupil comparisons use matched enrolment and September–August CPI.

The CPI adjustment measures general purchasing power, which can change at a different rate from schools’ own costs. [Quarterly population][quarterly-pop] · [Monthly CPI][monthly-cpi] · [Per-pupil methods and historical context][methods]

Build the figures and data tables offline after installing the pinned packages. An explicit output directory also receives a copy of this README. [October report and supporting evidence][october-report]

```bash
python -m pip install -r requirements.txt -c constraints.txt
python -m unittest discover -v
python generate_all_charts.py --output-dir validation-output
```

## Contributor workflow

Contributors must verify each figure against official Government of Canada or Government of Alberta data and flag any figure they cannot reproduce. Read [AGENTS.md](AGENTS.md) before editing. For changes to data, calculations or charts, run the commands above and check that the affected figures agree across the report, charts and CSVs.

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
