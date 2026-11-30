# Care Coordination Alignment

All data in this project are synthetic. This page describes an analysis and a dashboard page. It is not a clinical determination.

## Purpose

VCARE CC Compass flags consults whose care coordination level (Basic, Moderate, Complex/Chronic, Urgent) does not track the urgency or work the consult needs. Results are labeled by action: candidates to **raise** the level and candidates to **lower** it. They are candidates for review, not proven errors.

## Basis

- VHA Directive 1110.04(1), Care Coordination.
- VA Community Care care coordination guidance on the four coordination levels and their contact frequencies.

Level inputs described in that guidance include urgency, listed complex conditions, listed basic services, behavioral-health or suicide flags, and CAN score. Clinical triage can adjust the level.

## Limits of the synthetic data

The 600-consult table has no expected-level column, CAN score, suicide-risk flag, or condition field. A mismatch is therefore a reason to review, not evidence of a wrong level.

## Findings (600 synthetic consults)

| Candidate group | Count |
| --- | --- |
| Raise: Stat at Basic or Moderate | 107 of 186 |
| Raise: High-risk at Basic | 23 of 84 |
| Raise: Basic Emergency Care that is Stat | 20 of 26 |
| Lower: Urgent or Complex/Chronic, not high-risk | 132 of 269 |
| Lower: Routine at Urgent | 80 of 117 |

Stat share is about 31% overall and 32% at Urgent, so level does not track urgency in this data.

## Overdue contact (open consults only)

Open means Status_Detail is Active, Scheduled, or Pending (366 of 600). Intervals follow the contact frequencies in the guidance.

| Level and interval | Past interval |
| --- | --- |
| Urgent, over 1 day | 25 of 67 |
| Complex/Chronic, over 7 days | 12 of 89 |
| Complex/Chronic, over 30 days | 7 of 89 |
| Moderate, over 30 days | 9 of 113 |
| Moderate, over 90 days | 1 of 113 |

The data do not support a finding that complex cases sit idle past their interval. The overdue signal sits at the Urgent level.

## Dashboard

The "Care Coordination Alignment" page is part of the Databricks dashboard "VCARE CC Compass: Facility High-Risk Findings". Counts are always shown. "<10 too small" appears only when the group is under 10.
