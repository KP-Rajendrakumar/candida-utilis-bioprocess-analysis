# Scientific analysis V3.0 — results and navigation

This release contains the supplied V3.0 descriptive reanalysis and audit of the experimental *Candida utilis* flask and bioreactor cultivation workbook. It does not constitute independent validation of the experimental data.

## Start here

- [Original source workbook](data/raw/Candida_utilis_raw_dataset.xlsx) — unchanged; source SHA-256 `0db1575b017cb2eef8a0091bf0c23cde5aba8681a3c774ce835b99268a420f2e`.
- [Read the analysis report first](reports/analysis_report.txt) — assumptions, caveats and validation limitations.
- [Consolidated analysis workbook](results/cleaned_tables/corrected_scientific_analysis.xlsx).
- [Key observed findings](results/summary/key_findings.csv).
- [Manifest](results/summary/manifest.json) — version, worksheet coverage, software versions and row counts.
- [Figures](figures/) — 21 descriptive plots.
- [Cleaned tables](results/cleaned_tables/) — structured exports and raw cell inventory.
- [Experiment-specific tables](results/individual_worksheets/) — EMS, inhibitor, amino acid, RSM and bioreactor outputs.
- [Summary and audit tables](results/summary/) — grouped summaries, model diagnostics and quality checks.

## Audit results reported by V3.0

| Measure | Count |
|---|---:|
| Recognized worksheets | 10 |
| Populated source cells inventoried | 9,818 |
| Calculation checks | 1,698 |
| Matched checks | 1,629 |
| Unresolved discrepancies requiring review | 59 |
| Compatible with possible rounding (unconfirmed) | 8 |
| Not checkable | 2 |
| Quality flags | 103 |
| Exploratory full quadratic RSM models | 8 |

Review [calculation checks](results/summary/calculation_checks.csv), [quality flags](results/summary/quality_flags.csv) and [analysis coverage](results/summary/analysis_coverage.csv). Discrepancies do not prove incorrect source values; possible rounding is not confirmed. Missing values and outliers were not automatically filled or deleted. Recorded and recalculated values remain separate. RSM models are exploratory, not experimental validation or proof of a causal effect or optimum. Some source statistical printouts and derived tables were not independently refitted. Replicate counts need experimental context; no automatic significance claims were made.

## Reproduction and attribution

The manifest records the software versions used. The [V3.0 notebook](notebooks/candida_utilis_bioprocess_analysis.ipynb) has been uploaded and a local computational reproduction passed on 23 December 2026: 32 CSV tables and 32 Excel worksheets matched within the stated tolerance, and all 21 figures had identical decoded pixels. See the [full reproduction report](reports/reproducibility_check_v3.md) for the test scope and limitations. The interactive Colab workflow was not independently tested.

The source workbook is verified against [Zenodo v3](https://doi.org/10.5281/zenodo.19854128), published by Palcevska, Raita, Kusnere and Geiba (2026) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [data provenance and attribution](data/README.md) and [dataset license notice](data/LICENSE.md). The source workbook is unchanged apart from its local filename; the tables and figures are derived analysis outputs.

## File inventory

The duplicate raw workbook from the archive was excluded because it matches the source workbook already in the repository. All 56 other archive entries were preserved byte-for-byte and organized as follows:

| Archive entry | Repository path |
|---|---|
| `analysis_report.txt` | [reports/analysis_report.txt](reports/analysis_report.txt) |
| `corrected_scientific_analysis.xlsx` | [results/cleaned_tables/corrected_scientific_analysis.xlsx](results/cleaned_tables/corrected_scientific_analysis.xlsx) |
| `figures/S01_biomass_timecourse.png` | [figures/S01_biomass_timecourse.png](figures/S01_biomass_timecourse.png) |
| `figures/S01_protein_endpoint.png` | [figures/S01_protein_endpoint.png](figures/S01_protein_endpoint.png) |
| `figures/S02_biomass_timecourse.png` | [figures/S02_biomass_timecourse.png](figures/S02_biomass_timecourse.png) |
| `figures/S02_protein_endpoint.png` | [figures/S02_protein_endpoint.png](figures/S02_protein_endpoint.png) |
| `figures/S03_EMS_mortality.png` | [figures/S03_EMS_mortality.png](figures/S03_EMS_mortality.png) |
| `figures/S04_OD_AEC.png` | [figures/S04_OD_AEC.png](figures/S04_OD_AEC.png) |
| `figures/S04_OD_GA.png` | [figures/S04_OD_GA.png](figures/S04_OD_GA.png) |
| `figures/S04_OD_MSO.png` | [figures/S04_OD_MSO.png](figures/S04_OD_MSO.png) |
| `figures/S05_biomass_timecourse.png` | [figures/S05_biomass_timecourse.png](figures/S05_biomass_timecourse.png) |
| `figures/S05_protein_endpoint.png` | [figures/S05_protein_endpoint.png](figures/S05_protein_endpoint.png) |
| `figures/S06_biomass_timecourse.png` | [figures/S06_biomass_timecourse.png](figures/S06_biomass_timecourse.png) |
| `figures/S06_protein_endpoint.png` | [figures/S06_protein_endpoint.png](figures/S06_protein_endpoint.png) |
| `figures/S06_RSM_observed_vs_fitted.png` | [figures/S06_RSM_observed_vs_fitted.png](figures/S06_RSM_observed_vs_fitted.png) |
| `figures/S06_RSM_residuals.png` | [figures/S06_RSM_residuals.png](figures/S06_RSM_residuals.png) |
| `figures/S07_biomass_timecourse.png` | [figures/S07_biomass_timecourse.png](figures/S07_biomass_timecourse.png) |
| `figures/S07_protein_endpoint.png` | [figures/S07_protein_endpoint.png](figures/S07_protein_endpoint.png) |
| `figures/S07_RSM_observed_vs_fitted.png` | [figures/S07_RSM_observed_vs_fitted.png](figures/S07_RSM_observed_vs_fitted.png) |
| `figures/S07_RSM_residuals.png` | [figures/S07_RSM_residuals.png](figures/S07_RSM_residuals.png) |
| `figures/S08_biomass_timecourse.png` | [figures/S08_biomass_timecourse.png](figures/S08_biomass_timecourse.png) |
| `figures/S09_biomass_timecourse.png` | [figures/S09_biomass_timecourse.png](figures/S09_biomass_timecourse.png) |
| `figures/S10_bioreactor.png` | [figures/S10_bioreactor.png](figures/S10_bioreactor.png) |
| `manifest.json` | [results/summary/manifest.json](results/summary/manifest.json) |
| `tables/amino_acid_profile_totals.csv` | [results/individual_worksheets/amino_acid_profile_totals.csv](results/individual_worksheets/amino_acid_profile_totals.csv) |
| `tables/amino_acid_profiles.csv` | [results/individual_worksheets/amino_acid_profiles.csv](results/individual_worksheets/amino_acid_profiles.csv) |
| `tables/analysis_coverage.csv` | [results/summary/analysis_coverage.csv](results/summary/analysis_coverage.csv) |
| `tables/biomass_replicate_summary.csv` | [results/summary/biomass_replicate_summary.csv](results/summary/biomass_replicate_summary.csv) |
| `tables/bioreactor_biomass_replicates.csv` | [results/individual_worksheets/bioreactor_biomass_replicates.csv](results/individual_worksheets/bioreactor_biomass_replicates.csv) |
| `tables/bioreactor_timeseries.csv` | [results/individual_worksheets/bioreactor_timeseries.csv](results/individual_worksheets/bioreactor_timeseries.csv) |
| `tables/calculation_checks.csv` | [results/summary/calculation_checks.csv](results/summary/calculation_checks.csv) |
| `tables/calculation_status_summary.csv` | [results/summary/calculation_status_summary.csv](results/summary/calculation_status_summary.csv) |
| `tables/EMS_plate_counts.csv` | [results/individual_worksheets/EMS_plate_counts.csv](results/individual_worksheets/EMS_plate_counts.csv) |
| `tables/EMS_reported_series.csv` | [results/individual_worksheets/EMS_reported_series.csv](results/individual_worksheets/EMS_reported_series.csv) |
| `tables/EMS_summary.csv` | [results/individual_worksheets/EMS_summary.csv](results/individual_worksheets/EMS_summary.csv) |
| `tables/flask_biomass_long.csv` | [results/cleaned_tables/flask_biomass_long.csv](results/cleaned_tables/flask_biomass_long.csv) |
| `tables/GA_cell_concentration.csv` | [results/individual_worksheets/GA_cell_concentration.csv](results/individual_worksheets/GA_cell_concentration.csv) |
| `tables/inhibitor_OD_long.csv` | [results/individual_worksheets/inhibitor_OD_long.csv](results/individual_worksheets/inhibitor_OD_long.csv) |
| `tables/key_findings.csv` | [results/summary/key_findings.csv](results/summary/key_findings.csv) |
| `tables/media_composition.csv` | [results/cleaned_tables/media_composition.csv](results/cleaned_tables/media_composition.csv) |
| `tables/missing_biomass_sensitivity.csv` | [results/cleaned_tables/missing_biomass_sensitivity.csv](results/cleaned_tables/missing_biomass_sensitivity.csv) |
| `tables/protein_calculations.csv` | [results/cleaned_tables/protein_calculations.csv](results/cleaned_tables/protein_calculations.csv) |
| `tables/protein_replicate_summary.csv` | [results/summary/protein_replicate_summary.csv](results/summary/protein_replicate_summary.csv) |
| `tables/quality_flag_summary.csv` | [results/summary/quality_flag_summary.csv](results/summary/quality_flag_summary.csv) |
| `tables/quality_flags.csv` | [results/summary/quality_flags.csv](results/summary/quality_flags.csv) |
| `tables/raw_cell_inventory.csv` | [results/cleaned_tables/raw_cell_inventory.csv](results/cleaned_tables/raw_cell_inventory.csv) |
| `tables/RSM_coefficients.csv` | [results/individual_worksheets/RSM_coefficients.csv](results/individual_worksheets/RSM_coefficients.csv) |
| `tables/RSM_cross_validation.csv` | [results/summary/RSM_cross_validation.csv](results/summary/RSM_cross_validation.csv) |
| `tables/RSM_model_diagnostics.csv` | [results/summary/RSM_model_diagnostics.csv](results/summary/RSM_model_diagnostics.csv) |
| `tables/RSM_model_metrics.csv` | [results/summary/RSM_model_metrics.csv](results/summary/RSM_model_metrics.csv) |
| `tables/RSM_observed_fitted.csv` | [results/individual_worksheets/RSM_observed_fitted.csv](results/individual_worksheets/RSM_observed_fitted.csv) |
| `tables/RSM_run_data.csv` | [results/individual_worksheets/RSM_run_data.csv](results/individual_worksheets/RSM_run_data.csv) |
| `tables/RSM_validation_refits.csv` | [results/individual_worksheets/RSM_validation_refits.csv](results/individual_worksheets/RSM_validation_refits.csv) |
| `tables/RSM_validation.csv` | [results/individual_worksheets/RSM_validation.csv](results/individual_worksheets/RSM_validation.csv) |
| `tables/sheet_inventory.csv` | [results/summary/sheet_inventory.csv](results/summary/sheet_inventory.csv) |
| `tables/treatments.csv` | [results/cleaned_tables/treatments.csv](results/cleaned_tables/treatments.csv) |
