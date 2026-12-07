**English** · [Español](README.es.md)

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# No. 05 · Tablero SROI

**Status:** ● In operation · **Pillar:** Institutional management · **Version:** 1.0 · **Data cut-off:** October 9, 2026 (tracking panel) and December 4, 2026 (review)

**Data cut-off: December 7, 2026 (team statistics sheet)**

> The Tablero SROI puts the cost and use of each resource in a single report, year by year, as a basis for valuing the social return on the library's investment.

**Full technical sheet:** [Google Docs](https://docs.google.com/document/d/1ermUmBkErbYgd1n7f4aAujtP0gOY0asQ87sz7IHNSQE/preview) · **Interactive replica:** [open](https://biblionova283-boop.github.io/institutional-management/tablero-sroi/demo/?lang=en)

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 1. Identification of the initiative

| Field | Information |
| --- | --- |
| Name | Tablero SROI: costs by resource and year to estimate the social return on investment. |
| Institution and unit | Higher-education institution - Library area. |
| Pillar in BiblioNova | Institutional management. |
| Status | In operation according to the panel (October 9, 2026). Public report opened on December 3, 2026. |
| Audience | Library management, deans' offices and administrative areas. |
| Team | Libraries team. |
| Contact | biblionova283@gmail.com |

## 2. Problem and opportunity

Every year a library invests in databases, books and journals, but turning that spending and the use of resources into an assessment of the return the institution receives is not a trivial task.

The opportunity is to bring together costs and use by resource and by year in a dashboard that makes it possible to decide what to keep and to show the social value of the library.

The valuation method and the assumptions are not documented; they are listed in section 9.

## 3. Solution and innovation

The dashboard is a Looker Studio report with a main page and an "SROI" tab. It shows the history of use by resource from 2020 to 2026 and two tables of costs by year, in two currencies, as a basis for estimating the social return on investment.

**What sets it apart**

- Costs and use in one place, by resource and by year.
- A seven-year series (2020 to 2026) in two currencies.
- Designed to turn usage data into decisions and into evidence of the library's social value.

**In one sentence:** The Tablero SROI puts the cost and use of each resource in a single report, year by year, as a basis for valuing the social return on the library's investment.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 4. How it works and technology support

An authorized person opens the report, reviews the usage history and the cost tables, and filters them by resource and year to compare investment and use.

| Component | Function | Support |
| --- | --- | --- |
| Usage history by resource | Use from 2020 to 2026. | Looker Studio report. |
| Cost table in pesos | Cost by resource and year; the counter shows 97 rows. | Looker Studio report. |
| Cost table in dollars | Cost by resource and year in another currency. | Looker Studio report. |
| "SROI" tab | Intended for the return calculation. | Not reviewed. |

## 5. Results and available figures

| Data point | Value | Date and source | How to read it |
| --- | --- | --- | --- |
| Years covered | 7 | December 3, 2026. Public report. | 2020 to 2026. |
| Rows in the peso table | 97 | December 3, 2026. | Table counter; not all were read. |
| Return calculations seen | 0 | December 3, 2026. | No calculation was seen on the page that was read. |
| Status in the panel | In operation | October 9, 2026. Library tracking panel. | With a published link. |
| Providers mapped | 97 (to be confirmed) | No period reported. Reported in the team statistics sheet, cut-off December 7, 2026. | The sheet cell reads "97 Proveedores mapeados 147 recursos medidos"; it is read this way but is ambiguous: to be confirmed. |
| Resources measured | 147 (to be confirmed) | No period reported. Same source. | Same ambiguous cell: to be confirmed. |
| Requests made | No data | December 7, 2026. Team statistics sheet. | The sheet has no figure. |

No amounts are published. During the review, repeated values were observed in the 2021 column and a duplicated year header in the dollar table; they are listed in section 9. A cost dashboard is not yet a return calculation.

## 6. Impact on students, faculty and management

| Group | Expected impact | Evidence to date |
| --- | --- | --- |
| Students | Indirect: better-informed subscription decisions. | No measurement. |
| Faculty | Indirect: continuity of the most-used resources in their area. | No measurement. |
| Management | Compare cost and use by resource to decide renewals and justify the investment. | Report with seven years of costs and use; no return calculation. |

The impact on management is a design expectation. It will be confirmed once a documented return method exists and decisions have been made with it.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 7. Implementation, difficulties and continuity

| Milestone | Date | Status |
| --- | --- | --- |
| Entry in the tracking panel | October 9, 2026 | In operation, with a published link. |
| Reading of the public report | December 3, 2026 | Done. |

**Difficulties**

- The return calculation and its method were not seen.
- There are two different report identifiers; it is not known which one is current.
- Repeated values and a duplicated year header pending validation.

**Continuity**

- Next steps: document the SROI method, assumptions and period; correct the repeated values and the header; define the data source and who maintains it.
- Sustainability: automate the annual update of costs and use.
- Expansion: add social-value indicators and comparison across resources.
- Replication: the structure of costs and use by resource can be reused in other libraries.

## 8. Evidence for the application

| Code | Evidence | What it supports | Access |
| --- | --- | --- | --- |
| E01 | Public Looker Studio report, opened on December 3, 2026. | Costs by resource and year in two currencies. | Public. |
|  | Tracking panel entry, October 9, 2026. | Status of the initiative. | Internal. |

## 9. Data pending validation

- Data source of the report and who is responsible for maintaining it.
- SROI method, assumptions and period; review of the "SROI" tab.
- Validation of the repeated values and of the duplicated year header.
- Which of the two report identifiers is the current one.
- Sheet code, start date, those responsible, budget and completion metrics.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 10. Innovation narrative for WURI

Libraries usually know how much their resources cost, but they rarely show what return those resources bring back to the institution. The Tablero SROI is the first step: putting cost and use by resource, year by year, in a single report.

The innovation lies in orienting the dashboard toward the social return on investment, not only toward spending, so that the library can justify its decisions with data.

Today the dashboard is in operation with seven years of costs and use. The return calculation has not yet been seen or documented, and the sheet says so openly.

---

Everything above comes from the current technical sheet; items marked pending are not verified.
