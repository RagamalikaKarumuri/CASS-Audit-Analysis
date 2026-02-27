# CASS-Audit-Analysis
Analyzing CASS Audit Data, a Month-over-Month Comparison

A data analysis project examining month-over-month trends in Continuing Analysis and Surveillance System (CASS) audit data across 8 MX maintenance categories for 2022 and 2023.

Project Overview
This project analyzes audit data Quality Assurance / Maintenance (MX) division to answer the following key questions:

Which MX audit types have the highest volume of completed audits in 2022 vs 2023?
Which audit types are generating the most non-compliant findings requiring corrective action?
Are non-compliance rates improving or worsening month-over-month?

The analysis covers 3,615 total audits across 8 MX audit categories and 16 months of data (Jan 2022 – Apr 2023), identifying 1,002 non-compliant items and surfacing critical quality trends for the QA team.

Raw Data Structure
The raw Excel file contains paired rows per audit type:
Row 1: Audit Result Count (total audits completed per month)
Row 2: Non-Compliant Items Count (total questions that resulted in a finding requiring corrective action)

Wide format reshaped to long format — 256 rows × 5 columns  ---- Cleaned Data (CASS_Clean_Data.csv)

Important Caveat
2022 has 12 full months of data. 2023 has only 4 months (Jan–Apr). Year-over-year comparisons use NC rates and monthly averages — not raw annual totals — to ensure fair comparison.

Key Findings
Audit Result Count
MX_Hangar dominates — 1,618 audits in 2022, accounting for ~67% of all audits
MX_Corporate is second highest with 478 in 2022 and 335 in just 4 months of 2023
Audit activity is increasing in 2023 — April 2023 recorded 418 total audits, the highest single month in the dataset

Critical Highlights

MX_Line NC rate jumped from 22.5% → 88.9% in just 4 months — 48 NC items from only 54 audits. Requires immediate root cause investigation.
MX_Corporate improved dramatically from 23.6% → 5.4% — a 77% reduction in NC rate while audit volume increased.
MX_Hangar NC rate worsened from 25.3% → 37.4% — significant given it accounts for the majority of all audit activity.
4 of 8 audit types are worsening in 2023, 2 are improving, 2 are stable.
