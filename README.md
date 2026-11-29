# Healthcare Claims Denials & Revenue Recovery — Power BI

Which insurance denials cost a hospital the most, which ones were preventable, and which denied dollars can still be recovered.

**Tools:** Excel · Power BI · Power Query · DAX
**Scope:** 1,200 claims · $6.1M billed in 2025 · 271 denial events · 1,325 payment and appeal events · 6 payers · 8 departments
**Team project** completed with a group of analysts through Amdari

---

## Business problem

A hospital in the HCA Healthcare network (the case study's reference organisation) faces recurring insurance claim denials that delay reimbursement, add administrative rework and put revenue at risk. Leaders had no single, reliable view of which denial reasons, payers and departments drive the problem, or which denied dollars can still be recovered.

Key questions:

1. What is the initial denial rate, and how did it trend in 2025?
2. How much value was denied, recovered, lost or still unresolved?
3. Which reasons are most frequent, and which cost the most?
4. Which payers and departments deny most, adjusted for volume?
5. How effective are appeals?
6. Which unresolved denials should be worked first?
7. Which denials are preventable, and who owns them?

## The data model

Five linked datasets modelled as a star schema in Power BI, plus two added tables:

| Table | Grain | Rows |
|---|---|---|
| Claims (fact) | One original claim | 1,200 |
| Denials | One denial event | 271 |
| PaymentsAndAppeals | One payment or appeal event | 1,325 |
| Payers | One payer | 6 |
| Departments | One department | 8 |
| ReasonMap (added) | One denial reason | 8 |
| Date (added) | One calendar day | 455 |

## Approach

1. **Define:** problem, objectives, KPIs and scope.
2. **Acquire:** inventory, data dictionary and keys.
3. **Assess:** 37 data-quality checks in Excel.
4. **Clean and reconcile:** 22 reconciliation tests and flags.
5. **Model:** star schema and 38 DAX measures.
6. **Analyse and build:** exploratory analysis and a seven-page dashboard.
7. **Validate and recommend:** 23 KPIs matched between Excel and DAX.

## Key findings

- **20.4% initial denial rate:** 245 of 1,200 claims denied at first submission, worth $1.09M (17.8% of billed value).
- **82% of denied value was administratively preventable.** Front-end patient-access errors (authorization, eligibility, member details) caused 40% of denials and 49% of denied dollars.
- **Frequency and cost tell different stories.** Missing documentation is the most frequent reason (41 claims); medical necessity is the costliest ($198K).
- **Payers differ sharply.** Summit Managed Care denies 29.5% of claims vs 11.1% for Medicare; CivicCare has the weakest appeal success (52%).
- **Appeals work but are not finished.** Completed appeals win 68% of the time and recovered $224.8K, yet $646K is still unresolved, 86% of it more than 90 days old.

![Claims Denial Overview dashboard](./images/claims-denial-overview.png)

## Recommendations

| # | Recommendation | Owner | Priority |
|---|---|---|---|
| 1 | Automate real-time eligibility and prior-authorization checks at scheduling and registration | Patient Access | High |
| 2 | Clear the aged backlog with a daily work queue ranked by value and age; escalate appeals over 90 days | Denials Management | High |
| 3 | Medical-necessity programme: payer criteria at order entry and physician-advisor review | Utilization Review | High |
| 4 | Escalate with Summit (eligibility) and CivicCare (timely filing, authorization) | Contracting | High |
| 5 | Pre-bill documentation checklist and coding edits in the claim scrubber | CDI / Coding | Medium |
| 6 | Stop repeat denials with duplicate-claim edits and re-denial tracking | Billing Office | Medium |

Proposed 12-month targets: initial denial rate under 10%, front-end share of denied value under 30%, and denied value older than 90 days under 25%.

![Appeals, recovery and unresolved denials](./images/appeals-recovery-unresolved.png)

---

## What's in this repository

```
hca-claims-denial-analysis/
├── dashboard/      # Power BI reports: full team report and a two-page summary
├── excel/          # analysis workbook: data quality, cleaning, reconciliation, KPI validation, EDA
├── data/           # raw synthetic claims, denials, payments/appeals, payers, departments (Excel)
├── presentation/   # 23-slide final presentation (PDF)
├── report/         # written project report (Word)
└── images/         # dashboard screenshots
```

- 📊 **[Final presentation (PDF)](./presentation/HCA_Claims_Denial_Presentation.pdf)**
- 📘 **[Project report (Word)](./report/HCA_Claims_Denial_Project_Report.docx)**: business understanding, project plan, data quality and cleaning, reconciliation, KPI rules, analysis, recommendations and limitations
- 🎛️ **[Team Power BI report](./dashboard/HCA_Claims_Denial_Team_Report.pbix)**: Executive Overview, Denial Reasons, Payer Performance, Department Performance, Recovery & Unresolved, Data Quality & Validation and a payer drill-through, plus reconciliation and KPI-definition pages
- 🎛️ **[Summary Power BI report](./dashboard/HCA_Claims_Denial_Summary.pbix)**: two pages, Claims Denial Overview and Appeals, Recovery & Unresolved (the screenshots above)
- 📗 **[Analysis workbook](./excel/HCA_Claims_Denial_Analysis.xlsx)**: 22 sheets covering the 37 data-quality checks, cleaning log, reconciliation, KPI dictionary and validation, EDA and insights

## Open the reports

1. Download or clone this repository.
2. Open either `.pbix` file in Power BI Desktop. The data is already loaded, so every page works straight away.
3. To refresh the team report, go to **Transform data → Edit parameters** and set **DataFilePath** to the full path of `excel/HCA_Claims_Denial_Analysis.xlsx` on your computer. Then select **Refresh**.

---

<sub>Team project completed through Amdari. The data is synthetic; HCA Healthcare is only the reference organisation, and none of these figures are HCA actuals. More projects: [audreytet.github.io](https://audreytet.github.io)</sub>
