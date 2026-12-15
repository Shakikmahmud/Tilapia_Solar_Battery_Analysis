# Electrical reliability and dissolved oxygen risk in solar–battery sizing for tilapia pond aeration

Reproducibility files for a simulation study of a grid-connected tilapia pond near Montería, Colombia. The study compares PV and battery choices under an electrical shortfall objective and a dissolved oxygen tail-deficit objective. It varies outage timing at shared cost ceilings. The model uses historical gridded weather, stipulated grid interruptions and illustrative pond oxygen coefficients.

## Run in Google Colab

1. Upload `Tilapia_Solar_Battery_Analysis.ipynb` to Google Colab and choose a CPU runtime.
2. Run all cells. At the weather processing section, select `data/NASA_POWER_Monteria_hourly_UTC_2015_2026.csv.gz` from this package if Colab prompts for the weather file. Upload the `.csv.gz` as supplied.
3. Find the generated CSVs and two analysis plots in `tilapia_reviewer_revision_results/` in the Colab file browser.

The notebook uses code cells and section headings. Saved outputs were cleared from the distribution after the reproduction check. The fixed reference outputs are supplied in `results/`.

## Run locally

Extract the package or clone the repository, then start a Jupyter kernel from the project root with Python 3.11 or later. Install the numerical dependencies with `python -m pip install -r requirements.txt`. Run the notebook from top to bottom. The weather file is read from `data/` and checked against the SHA-256 of the uncompressed CSV. Leave `CALIBRATION_CSV = None` for the reported simulation.

To regenerate the four manuscript figures and the graphical abstract from the reference results, run `python make_figures.py`. To use outputs from a fresh notebook run, run `python make_figures.py --results tilapia_reviewer_revision_results`. The figure script saves vector PDFs, TIFFs and PNGs in `figures/`.

## Files

| Path | Contents |
| --- | --- |
| `Tilapia_Solar_Battery_Analysis.ipynb` | Weather processing, selection, held-out evaluation and analysis plots |
| `data/` | NASA POWER weather snapshot and uncompressed CSV checksum |
| `results/` | Manuscript settings and 13 reference CSV tables covering choices, matched outages, yearly scores, sensitivity and event diagnostics |
| `manuscript_figures/` | Four vector figures referenced by the manuscript |
| `make_figures.py` | Rebuilds the publication figures from CSV output |
| `pond_workbook_audit/` | Summary and daily aggregation for the public workbook screened for calibration |
| `audit_pond_workbook.py` | Optional script that reproduces the workbook audit from the original `.xlsx` |
| `Verification.txt` | Notebook execution and numerical comparison against the archived tables |

The primary results are in `results/primary_budget_summary.csv`. The equipment selections and held-out year-level performance are in `results/selected_designs.csv` and `results/heldout_results_by_weather_year.csv`. The reference tables also contain the two equipment designs carried from the earlier pilot into the evaluation.

## Data sources

The [NASA POWER Hourly Point API](https://power.larc.nasa.gov/docs/services/api/temporal/hourly/) supplied surface solar irradiance (`ALLSKY_SFC_SW_DWN`) and 2 m air temperature (`T2M`) at 8.75° N, 75.88° W. The bundled archive contains 96,456 hourly records from 1 January 2015 through 1 January 2026 UTC inclusive. Local years 2015–2019 were used for sizing. The held-out years were 2020–2022 and 2025. The 2023 and 2024 pilot years were excluded. The documented checksum applies to the uncompressed CSV, including its original metadata header.

The publicly archived [Montería pond workbook](https://doi.org/10.17632/3g2b4sh65m.1) was audited for suitability as a calibration source and excluded from calibration. To recreate the audit, download the original workbook from the DOI and run `python audit_pond_workbook.py PATH_TO_ORIGINAL.xlsx`. Site-specific oxygen response, farm electricity demand and grid reliability remain unvalidated.
