# Wheel Fitment Atlas: original-equipment wheel and tyre measurements

Open dataset of the wheels and tyres fitted at the factory on **313 car generations from 37 makes (1,350 fitments)**,
compiled by [Onyx Forged](https://onyxforgedwheels.com) and checked between 10 October and 4 December 2026.
Every row cites the documents its figures come from.

Browse it online: [wheel fitment atlas (EN)](https://onyxforgedwheels.com/en/wheel-fitment-atlas) ·
[atlas des cotes de jantes (FR)](https://onyxforgedwheels.com/atlas-cotes-jantes)

## Files
| File | Content |
|---|---|
| `data/wheel-fitment-atlas-en.csv` | English column names and labels |
| `data/atlas-cotes-jantes-origine-fr.csv` | Same data, French column names and labels |
| `data/atlas-cotes-jantes-origine-fr.json` | Same data as JSON (French keys) |
| `data/ev-wheel-fitment-data.csv` | Electric cars: original wheels, tyres, kerb mass and axle loads (see below) |
| `data/jantes-voitures-electriques.csv` | Same EV table, French column names and labels |
| `data/SHA256SUMS` | Checksums |

## Columns (English CSV)
`make, model, generation, year_start, year_end` identify the car; `page` links to its page on onyxforgedwheels.com;
`version` and `fitment` describe the trim and the fitment (e.g. "19 inches", winter tyres); `fitment_type` says whether it is
original equipment.
Front and rear: `*_diameter_in`, `*_width_in` (inches), `*_offset_et_mm` (ET offset, mm; `*_offset_et_tenth_mm` when the
document gives a decimal), `*_tyre`.
Hub: `bolt_pattern` (PCD), `centre_bore_mm`, `thread`, `fixing` (bolts or nuts), `seat`, `tightening_torque_nm`,
`centre_lock_torque_nm`.
`checked_on` is the date of the last check; `sources` lists every document consulted, separated by ` | `.

## Electric cars: wheels, tyres and axle loads
`data/ev-wheel-fitment-data.csv` (added 10 December 2026): **105 original fitments of 24 electric cars** (Tesla Model 3, Y, S
and X, Polestar 2, Porsche Taycan, Audi e-tron GT and Q4 e-tron, BMW i3, i4, i5, i7, iX1 and iX2, MG4, Cupra Born, BYD Seal and
Sealion 7, Hyundai Ioniq 5 N, Kia EV6 GT, Jaguar I-Pace, Mercedes EQE, Renault 5 E-Tech, Volvo XC40 Recharge). Each row gives the
front and rear wheel width, diameter and ET offset, the tyres with load and speed index, the kerb mass, the maximum front and
rear axle loads and the minimum load per wheel (half the highest axle load). 93 rows are confirmed by Swiss type approvals
(FEDRO/ASTRA open data, approval numbers in `sources_dimensions`), the others by Tesla service and owner's manuals (page
addresses in the row). Read online: [EV wheel fitment data](https://onyxforgedwheels.com/en/blog/ev-wheel-fitment-data) ·
[jantes des voitures électriques](https://onyxforgedwheels.com/blog/jantes-voitures-electriques-donnees).

## Sources
Mainly the Swiss Federal Roads Office (FEDRO/ASTRA) type-approval open data, NHTSA filings (United States) and manufacturer
manuals and catalogues. Third-party fitment databases are used for cross-checking only and are cited as such.
Only numerical facts are taken from these documents. If you spot a difference with a source, open an issue: it gets corrected
and your source credited.

## Licence
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`). Free to reuse, including commercially, provided you
credit the source with a link, for example:

> Wheel Fitment Atlas, Onyx Forged, https://onyxforgedwheels.com/en/wheel-fitment-atlas (CC BY 4.0)

> EV wheel fitment data, Onyx Forged from FEDRO and Tesla, https://onyxforgedwheels.com/en/blog/ev-wheel-fitment-data (CC BY 4.0)
