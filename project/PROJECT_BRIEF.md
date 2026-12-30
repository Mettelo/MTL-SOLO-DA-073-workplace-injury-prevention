# Project brief — MTL-SOLO-DA-073

## Objective
Which three reported accident kinds should a selected industry investigate for prevention training?

## Scope and data
**Official dataset:** [HSE RIDDOR reported injuries](https://www.hse.gov.uk/statistics/tables/)

Under RIDDOR Injuries download RIDKIND, Table 2 (non-fatal injuries to employees by accident kind and broad industry); direct https://www.hse.gov.uk/statistics/assets/docs/ridkind.xlsx . Use HSE notes and latest two complete comparable years.

**Required scope:** One broad industry (choose construction); latest two complete comparable reporting years available in workbook. Do not analyse individual incidents or fatal injuries.

**Fields to locate:** reporting year; industry; accident kind; non-fatal injury count; total count; reporting notes; provisional flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which accident kinds account for most reported injuries?
2. Which increase on comparable periods?
3. Which three prevention themes need further workplace evidence?

## Required output grain
`injury_summary.csv`: year,industry,accident_kind,reported_count,total_count,share_pct,year_change_count. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Read table notes, remove header/footer/total rows from category set, preserve totals separately. Select construction and years with like definitions. Normalize counts and accident labels.
2. Compute count/share changes and rank top kinds. Separate unknown category.
3. Do not infer exposure-adjusted risk without workforce denominators..

## Metrics
- reported count
- category share = category count / total reported non-fatal injuries ×100
- count change = current minus previous
- share change (pp)

## Required visualisations and decision
Ranked accident-kind counts and two-year comparison chart with reporting coverage note.

Three prevention training topics with evidence, proposed review owner and a follow-up measure; not individual safety instructions.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. One broad industry (choose construction); latest two complete comparable reporting years available in workbook. Do not analyse individual incidents or fatal injuries.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).