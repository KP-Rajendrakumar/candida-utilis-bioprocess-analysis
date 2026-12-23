# Candida utilis Bioprocess Analysis

This project explores how different cultivation conditions affect biomass and protein production in *Candida utilis*. I chose a published experimental dataset from Riga Technical University to learn how Python can help organize, analyze and interpret biotechnology research data.

The analysis covers ten worksheets, including media tests, mutant screening, response surface experiments and a 5 L bioreactor study. The original measurements are kept unchanged.

[Open in Google Colab](https://colab.research.google.com/github/KP-Rajendrakumar/candida-utilis-bioprocess-analysis/blob/main/notebooks/candida_utilis_bioprocess_analysis.ipynb) · [Results workbook](results/cleaned_tables/analysis_results.xlsx) · [Analysis guide](analysis_guide.md) · [Original dataset](https://doi.org/10.5281/zenodo.19854128)

## What the project covers

- Biomass growth and protein measurements in shake-flask experiments.
- Media composition, mutant screening and amino acid inhibitor experiments.
- Exploratory response surface models (RSM), antifoam testing and bioreactor measurements.
- Calculation checks and data-quality issues that need further review.

| Analysis outputs | Count |
| --- | ---: |
| Experimental worksheets | 10 |
| Populated cells inventoried | 9,818 |
| Flask biomass records, including missing observations | 1,002 |
| Flask group/day summaries | 334 |
| CSV tables | 32 |
| Figures | 21 |
| Exploratory full quadratic RSM models | 8 |

## Example figures

| Biomass growth in media test 1 | Measurements during 5 L bioreactor cultivation |
| :---: | :---: |
| ![Media test 1 biomass](figures/media_test_1_biomass.png) | ![Bioreactor cultivation](figures/bioreactor_cultivation.png) |

[See all figures](figures/).

## Selected findings

| Experiment | Treatment or run | Mean biomass (g/L) | Time |
| --- | --- | ---: | --- |
| Media test 1 | Control | 35.10 | Day 7 |
| Media test 2 | Medium 12 | 17.40 | Day 7 |
| Mutant test | GA 17, medium 1 | 29.20 | Day 7 |
| RSM experiment 1 | Run 11 | 20.53 | Day 5 |
| RSM experiment 2 | Runs 3 and 5 (tie) | 23.40 | Day 6 |
| 5 L bioreactor | GA39 | 23.87 | Hour 25 |

These flask values are the highest observed final-day means in their respective experiments. The bioreactor value is the highest measured mean in one reactor run. Each mean uses three recorded measurements, but biological independence is not established. These observations are descriptive, not proof of an optimum or a statistically significant difference. [Full findings table](results/summary/key_findings.csv).

## Checking the data

| Calculation check | Count |
| --- | ---: |
| Matched | 1,629 |
| Discrepancies to review | 59 |
| Possible rounding differences (unconfirmed) | 8 |
| Not checkable | 2 |
| **Total** | **1,698** |

There are also 103 quality flags. Missing observations were not automatically filled, and outliers were not removed. The recorded and recalculated values are kept separately so they can be compared with the original worksheet. [Calculation checks](results/summary/calculation_checks.csv) · [Quality flags](results/summary/quality_flags.csv).

## How the analysis works

```mermaid
flowchart TD
    A[Original Excel workbook] --> B[Check workbook layout and extract data]
    B --> C[Organize measurements]
    C --> D[Calculate summaries and exploratory RSM fits]
    C --> E[Check recorded calculations]
    D --> F[Tables and figures]
    E --> G[Data quality report]
    F --> H[Results archive]
    G --> H
```

## Project files

| Folder or file | What it contains |
| --- | --- |
| [data/](data/) | Original workbook, citation and license |
| [notebooks/](notebooks/) | Python notebook and instructions |
| [results/](results/) | Excel workbook, CSV tables and summaries |
| [figures/](figures/) | Growth curves, protein plots and model diagnostics |
| [reports/](reports/) | Data quality and reproducibility reports |
| [requirements.txt](requirements.txt) | Python packages |
| [analysis_guide.md](analysis_guide.md) | Guide to the results and original output filenames |

## Run the analysis

1. Download the [original Excel workbook](data/raw/candida_utilis_dataset.xlsx).
2. [Open the notebook in Colab](https://colab.research.google.com/github/KP-Rajendrakumar/candida-utilis-bioprocess-analysis/blob/main/notebooks/candida_utilis_bioprocess_analysis.ipynb) and connect to a Python runtime.
3. Run the code cell and upload the workbook when prompted.
4. Download the results ZIP and read the included report.

The notebook expects this specific workbook layout, not an arbitrary Excel file. See the [run instructions](notebooks/run_analysis.md). It uses Python, pandas, NumPy, openpyxl and Matplotlib.

## Reproducibility

A local rerun on 23 December 2026 reproduced the published results:

- All 32 CSV tables and 32 Excel worksheets matched within the stated numeric tolerance.
- All 21 figures had identical decoded pixels.
- The calculation report was byte-identical.
- No unmatched cells were found among 132,763 compared CSV cells.

Six RSM tables had tiny floating-point differences. The rerun used different Python and NumPy versions. See the [test report](reports/reproducibility_check.md) for the environment and tolerance. The interactive Colab workflow was not separately tested.

## What the results do not establish

The project is a descriptive reanalysis, not a new laboratory experiment. The 59 discrepancies need review against the source records, and possible rounding remains unconfirmed. The RSM fits do not establish a causal effect or an externally validated optimum. Some source statistical printouts were not independently refitted. Reproducing the analysis does not validate the laboratory measurements themselves.

## Data source and credit

The experiments were conducted by researchers at Riga Technical University. Their data were published on Zenodo. This project uses their data for an independent student analysis.

Palcevska, J., Raita, S., Kusnere, Z., & Geiba, Z. (2026). *Experimental dataset on mutant generation, amino acid inhibitor-based screening, and process optimization for enhanced protein and essential amino acid production in Candida utilis* (Version v3) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.19854128

The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The raw file was renamed but its contents are unchanged; its MD5 checksum matches the Zenodo record. The tables, figures and reports are derived analyses, not the original researchers' interpretations or an endorsement by them. More details: [data source](data/README.md) and [dataset license](data/LICENSE.md).

## Code license

The Python analysis code, including the code in the Google Colab notebook, is available under the [MIT License](LICENSE) to the extent that the project author holds the necessary rights. The MIT License applies to the analysis software only and does not replace the original dataset's CC BY 4.0 license or any third-party license. Please retain the dataset attribution when reusing the data or derived analyses.

## About me

**Rajendrakumar** — Biotechnology undergraduate interested in industrial biotechnology, bioprocess development and scientific data analysis.

[GitHub profile](https://github.com/KP-Rajendrakumar)
