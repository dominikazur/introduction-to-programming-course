# Lab 08 notes

## In class

- POMM arrow direction and the signs that support it
- How I checked the station location match
- CAND's missing comparison date and how the map shows it

## Homework

### D. Fault trace

- What could appear if I plotted all fault rows as one line
Plotting all fault rows in a single plt.plot() call connects the end of one disconnected segment straight to the start of the next, creating false straight lines across the map.
- Two stations near the fault, their signed offsets, and how their directions compare
POMM: delta_east_mm = -37.706 mm, delta_north_mm = 10.535 mm (moves west and north).
MIDA: delta_east_mm = 22.872 mm, delta_north_mm = -45.379 mm (moves east and south).   Comparison: Their signs are opposite in both components-POMM moves northwest while MIDA moves southeast—so their arrows point in opposite directions across the San Andreas Fault

### E. Date arguments

- One error I got from a date test and what caused it
When running python map_offsets.py --before 2004-09-29 --after 2004-09-27, I got the error: --before must be earlier than --after. This was caused by the dates being reversed, which triggered the if args.before >= args.after: validation check in parse_args()

### F. Compare the runs

| Run | Usable offsets | POMM East (mm) | POMM North (mm) | CAND status |
|---|---:|---:|---:|---|
| Standard | 13 | -37.706 | 10.535 | comparison unavailable |
| Later | 14 | -50.581 | 23.194 | ok |
- Change in POMM's signed offsets and what happened to the arrow length
East changed by -12.875 mm (from -37.706 to -50.581 mm) and North changed by +12.659 mm
(from 10.535 to 23.194 mm). Both components grew larger in magnitude, so the arrow became longer (from about 39.15 mm to 55.65 mm)
- Which CAND observations explain its status in each run
In the standard run (2004-09-27 to 2004-09-29), `CAND` is `comparison unavailable` because its 2004-09-29 observation is missing from `data/positions/CAND.csv`. In the later run (2004-09-27 to 2004-10-04), both dates are present in `CAND.csv`, so its status is `ok` (`delta_east_mm` = 34.200 mm, `delta_north_mm` = -50.737 mm).
- Extra period of motion included in the later comparison:
The later run includes the additional five days of postseismic motion between 29 September and 4 October 2004