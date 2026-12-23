# Run the Candida utilis analysis V3.0

[Open in Google Colab](https://colab.research.google.com/github/Rajendrakumar10-max/candida-utilis-bioprocess-analysis/blob/main/notebooks/candida_utilis_bioprocess_analysis.ipynb)

1. Download the [original Excel workbook](../data/raw/Candida_utilis_raw_dataset.xlsx).
2. Open the notebook in Colab and connect to a Python runtime.
3. Run the single code cell. When prompted, upload the original XLSX (not the previous output ZIP).
4. Download the generated ZIP and first read its analysis report.
5. Compare its manifest, quality checks and table row counts with the [published V3.0 outputs](../ANALYSIS_V3.md).

The notebook is specifically designed for the layout of the ten-sheet Candida utilis workbook. It is not a universal dataset parser. It installs missing Python packages as required: numpy, pandas, openpyxl and matplotlib. The previous run's recorded versions are in the [manifest](../results/summary/manifest.json); matplotlib was not version-recorded. Colab runtime versions can differ.

The published notebook retains the original analysis logic; stored cell outputs, transient Colab metadata and a redundant introductory text block were removed. A local computational reproduction completed on 23 December 2026 with all 32 CSV tables and 32 Excel worksheets matching within the stated numerical tolerance, and all 21 figures having identical decoded pixels. See the [reproducibility report](../reports/reproducibility_check_v3.md). The interactive Colab upload/download workflow was not independently tested. Reproduction is not certification of laboratory data; see the [audit report](../reports/analysis_report.txt).

The workbook is sourced from [Zenodo v3](https://doi.org/10.5281/zenodo.19854128) under CC BY 4.0. See [data provenance and citation](../data/README.md) for author attribution and the [dataset license notice](../data/LICENSE.md).
