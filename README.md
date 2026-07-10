# Where Fire Meets Home: Wildfire Structure Loss by California County

A small geospatial analysis of CAL FIRE's Damage Inspection (DINS) records — 132,522 point-level
structure inspections from California wildfires, 2013–2025 — asking a simple question: **where has
wildfire already destroyed the most homes and buildings, and what was lost?**

![Top 10 California counties by destroyed structures and by assessed value lost](wildfire_charts.png)

## Problem

Which California counties have recorded the most historical structure loss from wildfire — by number
of destroyed structures and by total assessed improved value lost — and what does that pattern
suggest is worth attention for community protection efforts?

This is a **historical-loss analysis**: it totals what damage inspectors recorded after past fires.
It does not predict future fire behavior, estimate the likelihood of future losses, or score any
county or community — the rankings describe only what has already happened and been recorded.

## Data

**CAL FIRE Damage Inspection (DINS) data** — one point per structure inspected within or near a
wildfire perimeter in the State Responsibility Area. This export contains **132,522 records and
46 fields** (CRS EPSG:6414, California Albers), covering incidents from **2013 to 2025**. Fields
used here: `DAMAGE`, `COUNTY`, `INCIDENTNAME`, `INCIDENTSTARTDATE`, `ASSESSEDIMPROVEDVALUE`, and
geometry. Construction-detail fields (roof, eaves, vent screens, siding, deck, defensive actions)
exist in the data but were deliberately not analyzed.

The GeoJSON (~176 MB) is not committed to this repository. It is published by CAL FIRE on
California's open-data portals (search for "CAL FIRE Damage Inspection DINS"); place the file in
`data/` to reproduce the notebook.

## Method

1. Load with GeoPandas and inspect: print the full `DAMAGE.value_counts()` before using the field,
   and check null rates on `COUNTY` (30 rows, ~0.02%), `CITY` (3,808, ~2.9%), and
   `ASSESSEDIMPROVEDVALUE` (6,040, ~4.6%).
2. **Define "destroyed":** the single `DAMAGE` value **`Destroyed (>50%)`** — the only
   destroyed-level category in the field, so nothing was combined. Partial-damage categories
   (`Affected (>0-10%)`, `Minor (10-25%)`, `Major (25-50%)`) and `Inaccessible` are not counted
   as destroyed.
3. Minimal cleaning: coerce `ASSESSEDIMPROVEDVALUE` to numeric; drop the 30 rows missing `COUNTY`
   or `DAMAGE`.
4. Rank counties two ways (count of destroyed structures; summed assessed improved value of
   destroyed structures), chart both, and map damage outcomes for the largest single incident.

## Findings

Statewide, **70,390** inspected structures are recorded as destroyed (`DAMAGE == "Destroyed (>50%)"`).

**Top 10 counties by count of destroyed structures:**

| Rank | County | Destroyed structures |
|---|---|---|
| 1 | Butte | 21,877 |
| 2 | Los Angeles | 18,253 |
| 3 | Sonoma | 8,010 |
| 4 | Lake | 2,912 |
| 5 | Napa | 2,486 |
| 6 | Shasta | 2,380 |
| 7 | Ventura | 1,472 |
| 8 | Santa Cruz | 1,437 |
| 9 | Plumas | 1,314 |
| 10 | Siskiyou | 1,070 |

The top ten counties account for 61,211 destroyed structures; the remaining 9,161 are spread
across the 39 other counties that recorded at least one destroyed structure. (18 destroyed records
lack a county entry and appear in no county ranking; 61,211 + 9,161 + 18 = 70,390.)

**Top 10 counties by total assessed improved value of destroyed structures**
(assessed value on county rolls — *not* rebuild or replacement cost):

| Rank | County | Assessed value lost |
|---|---|---|
| 1 | Napa | $16.48 B |
| 2 | Los Angeles | $7.10 B |
| 3 | Butte | $5.05 B |
| 4 | Sonoma | $4.78 B |
| 5 | Riverside | $4.30 B |
| 6 | San Diego | $1.28 B |
| 7 | Ventura | $0.50 B |
| 8 | Lake | $0.50 B |
| 9 | Santa Cruz | $0.32 B |
| 10 | Shasta | $0.31 B |

Eight of ten counties appear in both rankings, so the two views broadly agree. They diverge at the
top: Napa is 5th by count but 1st by value, driven by hundreds of high-value commercial buildings
(Napa Valley wineries among them) destroyed largely in the 2020 Glass Fire, while Riverside and
San Diego enter the value list partly on records with implausibly large assessed values that appear
to be data-entry errors (e.g., mobile homes recorded near $387M). The count ranking is the more
robust of the two.

![Structure damage outcomes for the 2018 Camp Fire, Butte County](wildfire_map.png)

The map shows the single largest incident in the dataset by inspected-structure count — the 2018
Camp Fire in Butte County (23,624 inspections, 18,804 destroyed). It depicts one incident only,
not a statewide pattern.

## Place-Based Story

**Butte County** experienced the most recorded structure loss in this dataset: 21,877 destroyed
structures, about $5.0B in assessed value. The overwhelming share — 18,804 destroyed structures —
came from the 2018 Camp Fire, which leveled most of the town of Paradise; the 2020 North Complex
(2,327) and 2024 Park Fire (440) added to the county's total.

**Los Angeles County** ranks second by count (18,253 destroyed structures, $7.1B assessed value),
and nearly all of it is recent: the January 2025 Eaton Fire (9,419 destroyed structures, in and
around Altadena) and Palisades Fire (6,845, in Pacific Palisades), on top of the 2018 Woolsey Fire
(1,462). Few places in the dataset show this much recorded loss concentrated in a single month.

**Napa County** illustrates why the two rankings differ. Its 2,486 destroyed structures rank fifth
by count, but its $16.5B in assessed value lost is the highest of any county — the 2020 Glass Fire
(917 destroyed structures) and 2017 Atlas Fire (779) destroyed commercial and winery buildings
whose assessed values dwarf typical homes.

## Caveats

- **Not a census of loss.** Per the dataset's own documentation, fire damage and poor access limit
  inspectors — not every impacted structure may be identified, so expect a margin of error.
- **Coverage.** The data covers the State Responsibility Area, not every wildfire-damaged structure
  statewide.
- **Assessed value ≠ cost to rebuild.** `ASSESSEDIMPROVEDVALUE` is the assessed value on county
  rolls, not rebuild/replacement cost or market value, and (per Prop 13 reassessment rules) often
  understates market value. Wherever a dollar figure appears in this project, it means assessed value.
- **Value totals contain apparent data-entry errors.** A single-story home recorded at $1.22B and
  mobile homes near $387M appear in the data; statewide, 344 records above $10M carry roughly half
  of all destroyed assessed value. County value totals are therefore sensitive to a handful of
  records and should be read with care.
- **County size matters.** County-level counts are influenced by how many total structures exist in
  fire-prone parts of that county, not purely by anything distinctive about those structures. A
  large, populous county will tend to rank higher partly because it has more structures in
  fire-prone areas overall.
- **Counts and dollars are a proxy for community exposure, not a full measure of impact.** They do
  not capture displacement, injury, or long-term economic effects on residents.
- **Nulls.** `COUNTY` is missing in 30 rows and `CITY` in ~2.9%; `ASSESSEDIMPROVEDVALUE` is missing
  in ~4.6% of records, so value totals slightly undercount. `COMMUNITY` and the construction-detail
  fields are frequently null.

## Why It Matters

Historical, place-based loss records show where wildfire has already reached homes — street by
street, structure by structure. That record is heavily concentrated: a handful of counties (Butte,
Los Angeles, Sonoma) account for the majority of all destroyed structures ever recorded in this
dataset. For community protection efforts — defensible-space programs, rebuilding standards,
evacuation planning, recovery funding — knowing where loss has actually occurred, and what kind of
loss (thousands of modest homes in Paradise vs. high-value commercial buildings in Napa Valley),
grounds those decisions in what communities have already lived through rather than in abstractions.

## Future Work (deliberately not attempted here)

- **Construction-feature correlation with damage outcome** — the DINS fields for roof, vents,
  siding, and defensive actions could support an analysis of which building characteristics
  co-occur with survival.
- **Normalizing county counts by total structure count** — converting raw counts to a rate would
  separate "large county, many structures" from "high loss relative to what's there."
- **Multi-year recurring-exposure analysis** — several counties (Napa, Sonoma, Butte) appear across
  multiple incidents in multiple years; a trend view could show that recurrence explicitly.
- **Interactive dashboard** — out of scope for this project by design.

## Repository

```
GIS1/
├── data/                      # POSTFIRE_MASTER_DATA_SHARE_….geojson (not committed, ~176 MB)
├── wildfire_analysis.ipynb    # the full analysis, executed top to bottom
├── wildfire_charts.png        # two county rankings, side by side
├── wildfire_map.png           # Camp Fire damage outcomes
├── requirements.txt
└── README.md
```

To reproduce:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook wildfire_analysis.ipynb
```
