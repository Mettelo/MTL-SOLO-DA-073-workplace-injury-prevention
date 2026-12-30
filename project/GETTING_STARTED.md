# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [HSE RIDDOR reported injuries](https://www.hse.gov.uk/statistics/tables/)

Under RIDDOR Injuries download RIDKIND, Table 2 (non-fatal injuries to employees by accident kind and broad industry); direct https://www.hse.gov.uk/statistics/assets/docs/ridkind.xlsx . Use HSE notes and latest two complete comparable years.

**Required scope:** One broad industry (choose construction); latest two complete comparable reporting years available in workbook. Do not analyse individual incidents or fatal injuries.

**Fields to locate:** reporting year; industry; accident kind; non-fatal injury count; total count; reporting notes; provisional flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for reporting year; industry; accident kind; non-fatal injury count; total count; reporting notes; provisional flag. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Read table notes, remove header/footer/total rows from category set, preserve totals separately. Select construction and years with like definitions. Normalize counts and accident labels.
2. Compute count/share changes and rank top kinds. Separate unknown category.
3. Do not infer exposure-adjusted risk without workforce denominators..

Pause and calculate one metric manually before charting. Illustrative: 40 of 200 reported injuries =20%; last year 30 => +10 reported injuries. Work from the actual data rather than the example.

## Day 6: build the charts
Ranked accident-kind counts and two-year comparison chart with reporting coverage note. Export the table to `outputs/injury_summary.csv` with columns year,industry,accident_kind,reported_count,total_count,share_pct,year_change_count. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Each count >=0.
2. category/total reconciliation (or documented non-additivity).
3. no suppressed values treated as zero.
4. five source cell checks.
5. no injury counts called incidence rates..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three prevention training topics with evidence, proposed review owner and a follow-up measure; not individual safety instructions.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).