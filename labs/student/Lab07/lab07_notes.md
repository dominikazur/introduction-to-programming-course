# Lab 07 notes

## In class

Our plan in plain language

- 

My prediction from the POMM time series

- East change and evidence
- North change and evidence

My calculation

- Dates used
- East change in mm
- North change in mm
- How I checked the result

## At home · The full POMM record

- File and reference frame
POMM.NA.tenv3
- Parsed date range and observation count
1999-08-22 to 2026-11-14, 9654 daily solutions
- One text field I checked against the DataFrame
Row 2 of POMM.NA.tenv3 has mjd = 51412, east_base_m = 1946, east_part_m = 0.647758-matches row 0 of the parsed DataFrame (1999-08-22)
- East and north values on 27 September 2004 after subtracting the reference position
0.0 mm East, 0.0 mm North
- A feature clearer in the zoom
The sudden jump on 28 September 2004 is clearer in the zoom
- Exported CSV header and first and last date
date,east_mm,north_mm
2004-07-01
2006-12-31

| Comparison between 27 and 29 September | East change (mm) | North change (mm) |
|---|---:|---:|
| Class CSV | -37.706 | +10.535 |
| Full NGL download | -37.706 | +10.535 |

How closely do the two estimates agree? If they differ, what do the source rows show?
They match exactly, so that means the code is reading, converting, and calculating everything accurately
Optional, 0 points. When does rapid motion after the earthquake become hard to distinguish from the later trend?
