---
name: forecast-accuracy
description: How well past forecasts matched what happened, for the team as a whole - by how far out the call was made, by stage and by quarter. Use for "are our forecasts any good", "how much slips". Never by person. Blocked until deal_history exists.
---

# Forecast accuracy

**Status: blocked.** Needs `deal_history` — a daily snapshot of stage, amount
and close date. Nothing today records what a deal looked like last month, so
there is no stored forecast to score.

Load `starmesh-core` in the same turn as your first data calls if it isn't loaded yet — don't wait on it.

Team level only (core §14). Never score or rank a person's forecasts. If asked
"who sandbags / whose forecasts are off", say Starmesh does not rank people,
give the team pattern, and list the specific deals whose close date or amount
moved, one at a time, most recent first.

## Refuse, and say exactly this
There's no history table. Current-state CRM cannot answer this — a deal whose
close date moved three times looks identical to one that never moved. Point at
`deal_history` as the fix.

**Do not approximate.** No proxy from current data is honest here.

## Once deal_history exists
1. `compare_periods` — forecast at T vs outcome, by horizon (never by person)
2. Slip rate: how often close dates move, and by how much
3. Amount drift: booked vs forecast at each stage
4. Break down by stage entered and by quarter

Metric: `forecast_accuracy` in `_metrics/`.
