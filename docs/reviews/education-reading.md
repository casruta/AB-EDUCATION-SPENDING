# First-sentence review of Alberta education spending

An independent reviewer read the [numbered openings](education-openings.txt) without the rest of the revised draft. The reviewer had seen the old report. This was an editorial test of the new outline, not a blind review of the original data.

## Initial reading

> Alberta spent more in total and 4.7% more per resident in current dollars, yet spending per resident on schools and post-secondary education fell 14.6% after inflation from 2018–19 to 2025–26. The 4.6% real increase per pupil applies to a different measure, school operating allocations over the final year, with preliminary enrolment. Changes in accounting and coverage limit comparisons, and consumer prices do not necessarily track school costs.

The reader flagged four issues. Line 5 now puts the denominator before both percentage changes. Line 15 gives fiscal-year population and price changes separately from July population totals. Line 19 removes escape characters. Line 39 no longer refers to three periods when line 31 names two.

## Second reading

> From 2018–19 to 2025–26, Alberta’s spending on schools and post-secondary education rose from $14.85 billion to $18.20 billion. Its fiscal-year population grew 17.1% and prices rose 22.5%. Spending per resident rose 4.7% in current dollars but fell 14.6% after inflation, from $4,209 to $3,597 in 2025 dollars. Revised school operating allocations rose 4.6% per pupil in real terms over the final year, using preliminary enrolment. Restatements and coverage changes limit comparisons across school years, and consumer prices need not track school costs.

The revised reading passed. The [fiscal table](../../budget_data/education_per_resident.csv) shows current and real indices of 104.704 and 85.448 against 100 in 2018–19. The [methods](../FISCAL_METHODS.md) distinguish the all-items consumer price index adjustment from the changing costs schools face. The 4.6% allocation comparison uses [separate evidence](../../budget_data/education_evidence.csv). The chart review checked the per-resident endpoints, the aligned population totals including the preliminary year, and full and 375 px displays against the retained data.

## Final reading after PR review

The reviewer asked for the purchasing-power threshold in the opening sentence of line 15 and a separate opening sentence for the allocation comparison. The reader reviewed the new outline again.

> From 2018–19 to 2025–26, Alberta needed a 43.45% rise in nominal education spending to keep purchasing power per resident steady as population and prices grew. Actual spending per resident rose 4.7% in current dollars but fell 14.6% after inflation. Real expenses per pupil excluding amortization fell 9.1% from 2018–19 to 2021–22 and 1.3% across 79 continuing authorities from 2023–24 to 2024–25. The subsequent 4.6% rise was in revised operating allocations per pupil, with preliminary enrolment.

The reader found the revised comparisons clear. Multiplying the population ratio (5,035,320.75 ÷ 4,301,173.25) by the price ratio (173.05 ÷ 141.225) gives 1.4344989, consistent with the 43.45% threshold after rounding.

## Attribution review in English and French

An independent AI reader read the numbered openings first.

> Alberta’s reported education spending per resident fell 14.6% after inflation from 2018–19 to 2025–26, while shorter per-pupil comparisons measure different things, with actual expenses falling and revised allocations rising in successive years using preliminary 2025–26 enrolment.

The reader asked which authorities the two comparisons included. The abstract now identifies schools and post-secondary institutions. The findings distinguish the 79 continuing authorities from the annual lists that the Alberta government used for allocations. The reader checked the revised passages and confirmed that the scope and preliminary count were clear.

A separate AI verifier checked both editions against the [fiscal methods](../FISCAL_METHODS.md), [per-pupil methods](../CURRENT_METHODS.md), [allocation schedule](../research/refresh-finance/allocation_roster_2026.json) and [matched statements](../research/refresh-finance/comparative79_research.json). The two Edmonton divisions are examples in the 79-authority comparison. Both Lloydminster divisions were excluded because funding and enrolment can cross provincial boundaries. The French text distinguishes reported expenses from inflation-adjusted amounts. No figures, calculations or source periods changed.

## Review of terminology and meaning in both languages

An independent AI reader read the openings first and then checked the complete English and French drafts. The reader understood the comparison as follows.

> From 2018–19 to 2025–26, Alberta’s education spending per resident rose 4.7% in current dollars and fell 14.6% after inflation. The school comparisons measure expenses and allocations separately.

A separate AI verifier checked the wording against the retained records. The fiscal records cover schools and post-secondary education. The 79 continuing school authorities reported expenses per pupil excluding amortization. Revised allocations use annual lists and preliminary 2025–26 enrolment. Budget 2026 compares a proposal for 2026–27 with a forecast for 2025–26.
