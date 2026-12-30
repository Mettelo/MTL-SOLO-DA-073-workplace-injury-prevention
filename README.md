# Workplace Injury Prevention Analysis

**MTL-SOLO-DA-073 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A safety programme needs to choose training themes based on recurring reported non-fatal injuries, rather than responding to isolated events.

**Decision owner:** Workplace safety programme manager at a fictional organisation.

**Commissioned decision:** Which three reported accident kinds should a selected industry investigate for prevention training?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [HSE RIDKIND XLSX](https://www.hse.gov.uk/statistics/assets/docs/ridkind.xlsx)
- [HSE tables index](https://www.hse.gov.uk/statistics/tables/)



**Official dataset:** [HSE RIDDOR reported injuries](https://www.hse.gov.uk/statistics/tables/)

Under RIDDOR Injuries download RIDKIND, Table 2 (non-fatal injuries to employees by accident kind and broad industry); direct https://www.hse.gov.uk/statistics/assets/docs/ridkind.xlsx . Use HSE notes and latest two complete comparable years.

**Required scope:** One broad industry (choose construction); latest two complete comparable reporting years available in workbook. Do not analyse individual incidents or fatal injuries.

**Fields to locate:** reporting year; industry; accident kind; non-fatal injury count; total count; reporting notes; provisional flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** HSE Crown copyright; OGL 3.0 where stated; cite HSE table and edition; verify specific workbook notice. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which accident kinds account for most reported injuries?
2. Which increase on comparable periods?
3. Which three prevention themes need further workplace evidence?

## 4. How to complete it

1. Read table notes, remove header/footer/total rows from category set, preserve totals separately. Select construction and years with like definitions. Normalize counts and accident labels.
2. Compute count/share changes and rank top kinds. Separate unknown category.
3. Do not infer exposure-adjusted risk without workforce denominators..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/injury_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: year,industry,accident_kind,reported_count,total_count,share_pct,year_change_count. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Ranked accident-kind counts and two-year comparison chart with reporting coverage note. |
| D4 | `docs/03-validation/test_results.csv` | All 5 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three prevention training topics with evidence, proposed review owner and a follow-up measure; not individual safety instructions. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- reported count
- category share = category count / total reported non-fatal injuries ×100
- count change = current minus previous
- share change (pp)

- Each count >=0.
- category/total reconciliation (or documented non-additivity).
- no suppressed values treated as zero.
- five source cell checks.
- no injury counts called incidence rates..

**Example (invented solely to demonstrate calculation):** Illustrative: 40 of 200 reported injuries =20%; last year 30 => +10 reported injuries.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-073-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
