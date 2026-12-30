# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [HSE RIDDOR reported injuries](https://www.hse.gov.uk/statistics/tables/)

Under RIDDOR Injuries download RIDKIND, Table 2 (non-fatal injuries to employees by accident kind and broad industry); direct https://www.hse.gov.uk/statistics/assets/docs/ridkind.xlsx . Use HSE notes and latest two complete comparable years.

**Required scope:** One broad industry (choose construction); latest two complete comparable reporting years available in workbook. Do not analyse individual incidents or fatal injuries.

**Fields to locate:** reporting year; industry; accident kind; non-fatal injury count; total count; reporting notes; provisional flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
HSE Crown copyright; OGL 3.0 where stated; cite HSE table and edition; verify specific workbook notice. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Each count >=0
- category/total reconciliation (or documented non-additivity)
- no suppressed values treated as zero
- five source cell checks
- no injury counts called incidence rates.