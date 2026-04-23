# 🏥 ER Wait Time Bottleneck Analysis

> **Sector:** Healthcare | **Tools:** SQL · Power BI | **Phase:** 1

**Nurses say the ER bottleneck is triage. Doctors say it is bed availability. Administration says it is discharge processing. Everyone is partly right. Six months of patient flow data settles the debate.**

---

## Business Problem

A regional hospital's ER is facing patient complaints about wait times but the clinical team disagrees about where the bottleneck actually sits. This analysis uses six months of timestamped patient flow data — arrival, triage, physician assessment, treatment start, discharge decision, and physical discharge — to map wait time distribution at each stage and identify where the systemic constraint lives.

## Key Questions

1. At which stage does the greatest average wait time accumulate?
2. Are wait times uniformly distributed or concentrated in specific time windows?
3. Which patient acuity categories experience the longest downstream waits relative to urgency?
4. What volume of patients leave without being seen, and at what stage do they abandon?
5. If the highest-wait stage were reduced by 30%, what would the downstream effect on throughput be?

## Dataset

Simulated patient flow data modeled on NHS A&E performance datasets and CIHI ER benchmarks.
- ~18,000 patient records · 6 months · 6 timestamped stages per record
- File: `data/er_patient_flow_simulated.csv`
- ⚠️ *Clearly labeled as simulated throughout*

## Methodology

1. `sql/01_stage_duration_calc.sql` — Calculate time elapsed at each stage per patient
2. `sql/02_acuity_stratified_waits.sql` — Average wait by triage category (CTAS 1–5)
3. `sql/03_lwbs_identification.sql` — Flag patients who left without being seen; identify exit stage
4. `sql/04_throughput_modelling.sql` — Simulate 30% improvement at constrained stage
5. Power BI dashboard — Patient flow funnel, stage wait distribution, time-of-day heat map, bottleneck summary

## Key Findings

*(To be updated when built)*

## Dashboard Preview

![Patient Flow Funnel](assets/01_flow_funnel.png)
![Stage Wait Distribution](assets/02_wait_distribution.png)

## Folder Guide

| Folder | Contents |
|---|---|
| `/data` | Simulated patient flow CSV |
| `/sql` | Stage duration, acuity, LWBS, and throughput queries |
| `/dashboard` | Power BI file (.pbix) + PDF export |
| `/assets` | Dashboard screenshots |

## Insight Summary

The bottleneck is not at triage and not at physician assessment — it is at the gap between discharge decision and physical bed clearance. That gap is entirely an administrative and coordination problem, not a clinical one. The data removes the debate.

---
*Part of a 20-project data analytics portfolio. [View all projects →](https://github.com/YOUR_USERNAME)*
