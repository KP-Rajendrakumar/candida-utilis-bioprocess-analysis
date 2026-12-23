# Candida utilis Bioprocess Analysis

**Scientific data analysis · Biotechnology · Python · Response surface modeling**

An undergraduate biotechnology portfolio project that uses Python to explore experimental *Candida utilis* cultivation data from flask studies and a 5 L bioreactor. The V3.0 workflow transforms a ten-sheet Excel workbook into structured data tables, descriptive statistics, exploratory models, figures and a transparent calculation audit — while keeping the original measurements unchanged.

[**Run the notebook in Google Colab**](https://colab.research.google.com/github/Rajendrakumar10-max/candida-utilis-bioprocess-analysis/blob/main/notebooks/candida_utilis_bioprocess_analysis.ipynb) · [Analysis guide](ANALYSIS_V3.md) · [Scientific report](reports/analysis_report.txt) · [Results workbook](results/cleaned_tables/corrected_scientific_analysis.xlsx) · [Reproducibility report](reports/reproducibility_check_v3.md) · [Source dataset](https://doi.org/10.5281/zenodo.19854128)

## Project objectives

- Explore biomass production, protein measurements and cultivation conditions across experiments.
- Extract and organize experimental measurements into table-specific, machine-readable datasets.
- Analyze growth trends, observed endpoints and exploratory response surface methodology (RSM) models.
- Document calculation discrepancies, data-quality flags and scientific assumptions instead of silently modifying source values.

## Analysis at a glance

| Scope | V3.0 output |
| --- | ---: |
| Experimental worksheets | 10 |
| Populated source cells inventoried | 9,818 |
| Flask biomass records (including expected missing observations) | 1,002 |
| Flask group/day summaries | 334 |
| Structured CSV tables | 32 |
| Scientific figures | 21 |
| Exploratory full quadratic RSM models | 8 |

The workbook covers two media tests, EMS lethality, amino acid inhibitor effects, mutant testing, two RSM experiments, RSM validation, antifoam testing and 5 L bioreactor cultivation.

## Selected visualizations

| Flask biomass time course — Media test 1 | Biomass measurements — 5 L bioreactor |
| :---: | :---: |
| ![Media test 1 biomass time course](figures/S01_biomass_timecourse.png) | ![Bioreactor measurements over time](figures/S10_bioreactor.png) |

[Explore all 21 figures](figures/). Figures represent recorded measurements and descriptive summaries, not independent evidence of statistical significance.

## Selected observed results

| Experiment | Treatment / run | Observed mean biomass (g/L) | Observation time |
| --- | --- | ---: | --- |
| Media test 1 | Control | 35.10 | Day 7 |
| Media test 2 | Medium 12 | 17.40 | Day 7 |
| Mutant test | GA 17, medium 1 | 29.20 | Day 7 |
| RSM experiment 1 | Run 11 | 20.53 | Day 5 |
| RSM experiment 2 | Runs 3 and 5 (tie) | 23.40 | Day 6 |
| 5 L bioreactor | GA39 | 23.87 | Hour 25 |

The flask values are the highest observed final-day means within their respective experiments. The reactor value is the maximum observed mean at a measured time point in one reactor run. Each listed mean uses three recorded measurements; independent biological replication is not established. These observations do not establish superiority, optimal cultivation conditions or significant differences.

Source: [key findings table](results/summary/key_findings.csv).

## Data quality and scientific rigor

V3.0 reports **1,698 calculation checks**:

| Audit outcome | Count |
| --- | ---: |
| Matched | 1,629 |
| Discrepancies requiring review | 59 |
| Compatible with possible rounding (unconfirmed) | 8 |
| Not checkable | 2 |

A further 103 quality flags were recorded. No original workbook cells were changed, no missing measurements were automatically imputed, and no outliers were deleted. Recorded and recalculated values are retained separately.

[Calculation checks](results/summary/calculation_checks.csv) · [Quality flags](results/summary/quality_flags.csv) · [Analysis coverage](results/summary/analysis_coverage.csv)

## Analysis workflow

```mermaid
flowchart TD
    A[Original Excel workbook] --> B[Workbook layout and source-cell audit]
    B --> C[Table-specific extraction and validation]
    C --> D[Descriptive statistics and exploratory RSM]
    C --> E[Calculation checks and quality flags]
    D --> F[Figures and structured results]
    E --> G[Audit report and manifest]
    F --> H[Downloadable analysis archive]
    G --> H
```

## Repository structure

| Directory / file | Contents |
| --- | --- |
| [data/raw/](data/raw/) | Original, unchanged Excel workbook |
| [notebooks/](notebooks/) | V3.0 Google Colab notebook and run instructions |
| [results/cleaned_tables/](results/cleaned_tables/) | Structured data exports and consolidated analysis workbook |
| [results/individual_worksheets/](results/individual_worksheets/) | Experiment-specific tables |
| [results/summary/](results/summary/) | Findings, model diagnostics, validation tables and manifest |
| [figures/](figures/) | Scientific visualizations |
| [reports/](reports/) | Scientific audit report |
| [requirements.txt](requirements.txt) | Python dependencies |
| [ANALYSIS_V3.md](ANALYSIS_V3.md) | Detailed output navigation and file inventory |

## Getting started

1. Download the [original source workbook](data/raw/Candida_utilis_raw_dataset.xlsx).
2. [Open the V3.0 notebook in Google Colab](https://colab.research.google.com/github/Rajendrakumar10-max/candida-utilis-bioprocess-analysis/blob/main/notebooks/candida_utilis_bioprocess_analysis.ipynb).
3. Connect to a Python runtime and run the code cell.
4. Upload the original XLSX workbook when prompted (not the previous results ZIP).
5. Download the generated ZIP and review the report, manifest and quality checks.

The notebook is designed for this specific ten-sheet workbook. It is not a general-purpose Excel parser. Refer to the [execution guide](notebooks/RUN_V3.md) and [software version manifest](results/summary/manifest.json) for details.

**Technology stack:** Python · Google Colab · pandas · NumPy · openpyxl · Matplotlib

## Computational reproducibility

**Passed — 23 December 2026.** The published notebook's Python source was executed using its local command-line entry point with the verified original workbook.

| Verification | Result |
| --- | --- |
| CSV tables | 32/32 matched within numeric tolerance (26 byte-identical) |
| Excel worksheets | 32/32 matched within numeric tolerance |
| Figures | 21/21 had identical decoded pixels |
| Calculation audit report | Byte-identical |
| Unmatched CSV cells | 0 of 132,763 compared |

Small floating-point differences in six RSM tables were within the declared absolute and relative tolerances (1e-8). The rerun used Python 3.12.16 and NumPy 2.3.5, rather than the original runtime versions. This test reproduced the published results locally; it did not separately test the interactive Colab upload/download workflow.

[Read the full reproducibility test report](reports/reproducibility_check_v3.md).

## Limitations and current status

- The analysis is descriptive and exploratory, not an independently certified laboratory validation.
- Unresolved discrepancies require review against source records. Possible rounding is not confirmed.
- RSM fits and internal holdouts do not establish externally validated predictions, causality or an optimum. Replicate independence must be assessed before inferential statistics.
- Some source statistical printouts and derived tables were not independently refitted.
- The local computational reproduction passed. It does not independently validate the original experimental observations, resolve the 59 discrepancies, or prove that the exploratory models are scientifically valid.

The [full scientific audit report](reports/analysis_report.txt) documents these limitations and assumptions in detail.

## Data provenance and attribution

This is an independent reanalysis of a publicly available research dataset created at Riga Technical University. The original researchers performed the experiments; this portfolio project extracts, audits, analyzes and visualizes their published data.

**Dataset citation:** Palcevska, J., Raita, S., Kusnere, Z., & Geiba, Z. (2026). *Experimental dataset on mutant generation, amino acid inhibitor-based screening, and process optimization for enhanced protein and essential amino acid production in Candida utilis* (Version v3) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.19854128

- **Source:** [Zenodo record, Version v3, 28 April 2026](https://zenodo.org/records/19854128).
- **Dataset license:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- **Integrity:** the original workbook is byte-preserved under a local filename. Its MD5 checksum matches the checksum shown on the Zenodo record (`68009b617fe1a4c0acf524371e9227bb`).
- **Changes:** the workbook was renamed, but its contents were not changed. The project adds structured exports, recalculations, statistical summaries, exploratory models, figures and audit reports. The derived outputs are not the original authors' analysis, and their endorsement is not implied.

See [data provenance and citation](data/README.md), [dataset license notice](data/LICENSE.md) and the [analysis manifest](results/summary/manifest.json). The upstream dataset license is retained for source material and is separate from any future license for the project's Python code. No separate code license has been selected.

## Author

**Rajendrakumar** · Biotechnology undergraduate

Interests: industrial biotechnology, bioprocess development, scientific data analysis and computational approaches to experimental research.

[GitHub profile](https://github.com/Rajendrakumar10-max)
