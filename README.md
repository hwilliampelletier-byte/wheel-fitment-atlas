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

## Sources
Mainly the Swiss Federal Roads Office (FEDRO/ASTRA) type-approval open data, NHTSA filings (United States) and manufacturer
manuals and catalogues. Third-party fitment databases are used for cross-checking only and are cited as such.
Only numerical facts are taken from these documents. If you spot a difference with a source, open an issue: it gets corrected
and your source credited.

## Licence
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE`). Free to reuse, including commercially, provided you
credit the source with a link, for example:

> Wheel Fitment Atlas, Onyx Forged, https://onyxforgedwheels.com/en/wheel-fitment-atlas (CC BY 4.0)
