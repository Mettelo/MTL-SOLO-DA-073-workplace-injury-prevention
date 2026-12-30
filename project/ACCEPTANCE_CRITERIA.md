# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Each count >=0 | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | category/total reconciliation (or documented non-additivity) | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | no suppressed values treated as zero | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | five source cell checks | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | no injury counts called incidence rates. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `year,industry,accident_kind,reported_count,total_count,share_pct,year_change_count` (unsupported optional values null with reason). |
| A4 | Ranked accident-kind counts and two-year comparison chart with reporting coverage note. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three prevention training topics with evidence, proposed review owner and a follow-up measure; not individual safety instructions. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.