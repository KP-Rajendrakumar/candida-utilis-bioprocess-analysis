# Analysis guide

The [original workbook](data/raw/candida_utilis_dataset.xlsx) contains ten experimental worksheets. The analysis separates the measurements into smaller tables, checks recorded calculations and creates plots for the different experiments.

## Where to start

- [Results workbook](results/cleaned_tables/analysis_results.xlsx) for all analysis tables in one file.
- [Key findings](results/summary/key_findings.csv) for selected observed results.
- [Analysis report](reports/analysis_report.txt) for calculation checks and scientific limitations.
- [Figures](figures/) for the plots.
- [Manifest](results/summary/manifest.json) for source-file, runtime and table information.

The analysis checked 1,698 calculations: 1,629 matched, 59 need review, eight could be rounding differences (not confirmed) and two could not be checked. It also recorded 103 quality flags. Review [calculation checks](results/summary/calculation_checks.csv), [quality flags](results/summary/quality_flags.csv) and [analysis coverage](results/summary/analysis_coverage.csv) before drawing conclusions. The original values were kept, even where a discrepancy or missing measurement was identified. The RSM models are exploratory, and some source statistical printouts were not independently refitted.

The [notebook](notebooks/candida_utilis_bioprocess_analysis.ipynb) reproduced the published analysis in a local Python environment on 23 December 2026. All 32 tables and Excel worksheets matched within tolerance and the 21 figures were pixel-identical. Read the [reproducibility report](reports/reproducibility_check.md) for details. The [data source and license](data/README.md) explain where the original observations came from.

## Original archive names and repository files

The archive produced by the notebook retains the original internal filenames and version metadata. The repository uses readable filenames for browsing, but the actual spreadsheets, CSV values, plots, manifest and generated report remain byte-identical to the original archive. The duplicate source workbook was excluded from the published outputs because it was already present under `data/raw/`.

| Archive entry | Repository path |
|---|---|
| `analysis_report.txt` | [reports/analysis_report.txt](reports/analysis_report.txt) |
| `corrected_scientific_analysis.xlsx` | [results/cleaned_tables/analysis_results.xlsx](results/cleaned_tables/analysis_results.xlsx) |
| `figures/S01_biomass_timecourse.png` | [figures/media_test_1_biomass.png](figures/media_test_1_biomass.png) |
| `figures/S01_protein_endpoint.png` | [figures/media_test_1_protein.png](figures/media_test_1_protein.png) |
| `figures/S02_biomass_timecourse.png` | [figures/media_test_2_biomass.png](figures/media_test_2_biomass.png) |
| `figures/S02_protein_endpoint.png` | [figures/media_test_2_protein.png](figures/media_test_2_protein.png) |
| `figures/S03_EMS_mortality.png` | [figures/ems_mortality.png](figures/ems_mortality.png) |
| `figures/S04_OD_AEC.png` | [figures/aec_inhibitor_od.png](figures/aec_inhibitor_od.png) |
| `figures/S04_OD_GA.png` | [figures/ga_inhibitor_od.png](figures/ga_inhibitor_od.png) |
| `figures/S04_OD_MSO.png` | [figures/mso_inhibitor_od.png](figures/mso_inhibitor_od.png) |
| `figures/S05_biomass_timecourse.png` | [figures/mutant_test_biomass.png](figures/mutant_test_biomass.png) |
| `figures/S05_protein_endpoint.png` | [figures/mutant_test_protein.png](figures/mutant_test_protein.png) |
| `figures/S06_biomass_timecourse.png` | [figures/rsm_1_biomass.png](figures/rsm_1_biomass.png) |
| `figures/S06_protein_endpoint.png` | [figures/rsm_1_protein.png](figures/rsm_1_protein.png) |
| `figures/S06_RSM_observed_vs_fitted.png` | [figures/rsm_1_observed_vs_fitted.png](figures/rsm_1_observed_vs_fitted.png) |
| `figures/S06_RSM_residuals.png` | [figures/rsm_1_residuals.png](figures/rsm_1_residuals.png) |
| `figures/S07_biomass_timecourse.png` | [figures/rsm_2_biomass.png](figures/rsm_2_biomass.png) |
| `figures/S07_protein_endpoint.png` | [figures/rsm_2_protein.png](figures/rsm_2_protein.png) |
| `figures/S07_RSM_observed_vs_fitted.png` | [figures/rsm_2_observed_vs_fitted.png](figures/rsm_2_observed_vs_fitted.png) |
| `figures/S07_RSM_residuals.png` | [figures/rsm_2_residuals.png](figures/rsm_2_residuals.png) |
| `figures/S08_biomass_timecourse.png` | [figures/rsm_validation_biomass.png](figures/rsm_validation_biomass.png) |
| `figures/S09_biomass_timecourse.png` | [figures/antifoam_test_biomass.png](figures/antifoam_test_biomass.png) |
| `figures/S10_bioreactor.png` | [figures/bioreactor_cultivation.png](figures/bioreactor_cultivation.png) |
| `manifest.json` | [results/summary/manifest.json](results/summary/manifest.json) |
| `tables/amino_acid_profile_totals.csv` | [results/individual_worksheets/amino_acid_profile_totals.csv](results/individual_worksheets/amino_acid_profile_totals.csv) |
| `tables/amino_acid_profiles.csv` | [results/individual_worksheets/amino_acid_profiles.csv](results/individual_worksheets/amino_acid_profiles.csv) |
| `tables/analysis_coverage.csv` | [results/summary/analysis_coverage.csv](results/summary/analysis_coverage.csv) |
| `tables/biomass_replicate_summary.csv` | [results/summary/biomass_replicate_summary.csv](results/summary/biomass_replicate_summary.csv) |
| `tables/bioreactor_biomass_replicates.csv` | [results/individual_worksheets/bioreactor_biomass_replicates.csv](results/individual_worksheets/bioreactor_biomass_replicates.csv) |
| `tables/bioreactor_timeseries.csv` | [results/individual_worksheets/bioreactor_time_series.csv](results/individual_worksheets/bioreactor_time_series.csv) |
| `tables/calculation_checks.csv` | [results/summary/calculation_checks.csv](results/summary/calculation_checks.csv) |
| `tables/calculation_status_summary.csv` | [results/summary/calculation_status_summary.csv](results/summary/calculation_status_summary.csv) |
| `tables/EMS_plate_counts.csv` | [results/individual_worksheets/EMS_plate_counts.csv](results/individual_worksheets/EMS_plate_counts.csv) |
| `tables/EMS_reported_series.csv` | [results/individual_worksheets/EMS_reported_series.csv](results/individual_worksheets/EMS_reported_series.csv) |
| `tables/EMS_summary.csv` | [results/individual_worksheets/EMS_summary.csv](results/individual_worksheets/EMS_summary.csv) |
| `tables/flask_biomass_long.csv` | [results/cleaned_tables/flask_biomass_measurements.csv](results/cleaned_tables/flask_biomass_measurements.csv) |
| `tables/GA_cell_concentration.csv` | [results/individual_worksheets/GA_cell_concentration.csv](results/individual_worksheets/GA_cell_concentration.csv) |
| `tables/inhibitor_OD_long.csv` | [results/individual_worksheets/inhibitor_od_measurements.csv](results/individual_worksheets/inhibitor_od_measurements.csv) |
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
