
# Retail Footfall Insight Memo

## Recommendation

The store should use weather forecasts and weekday patterns together
when planning staffing. More staff should be considered on warmer
days and on Saturday, which had the highest average footfall.
Temperature should support staffing decisions rather than determine
them by itself.

## Evidence

The correlation between temperature and footfall was
**0.656**, indicating a
**strong positive correlation**.
Warmer days were therefore generally associated with higher customer
footfall.

The temperature-only regression had an **R² of
0.431**. Temperature explained approximately
**43.1%** of the variation in footfall.

The regression slope suggests that each 1°C increase was associated
with approximately **24.32 additional visitors**.

Adding day of the week increased the full-data model R² to
**0.758**. This suggests that weekday patterns contain
useful information beyond temperature alone.

Saturday had the highest average footfall at approximately
**1,358 visitors**, compared with approximately
**954 visitors** on Monday.

## Business impact

Using the forecast and weekday model could help managers reduce
understaffing on busy days while avoiding unnecessary staffing costs
on quieter days. The live prediction should be treated as an early
planning estimate and compared with promotions, events and recent
store performance.

## Caveat

The results show association, not causation. Warm days may coincide
with holidays, promotions or seasonal events that are the real reason
for higher footfall. The presence of incorrect raw temperatures also
means that the dataset cannot be assumed to be perfectly accurate.
The analysis checks obvious errors, duplicates, weekday consistency
and invalid ranges, but realistic-looking mistakes may still remain.
