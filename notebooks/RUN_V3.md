# Run the Candida utilis analysis V3.0

[Open in Google Colab](https://colab.research.google.com/github/Rajendrakumar10-max/candida-utilis-bioprocess-analysis/blob/main/notebooks/candida_utilis_bioprocess_analysis.ipynb)

1. Download the [original Excel workbook](../data/raw/Candida_utilis_raw_dataset.xlsx).
2. Open the notebook in Colab and connect to a Python runtime.
3. Run the single code cell. When prompted, upload the original XLSX (not the previous output ZIP).
4. Download the generated ZIP and first read its analysis report.
5. Compare its manifest, quality checks and table row counts with the [published V3.0 outputs](../ANALYSIS_V3.md).

The notebook is specifically designed for the layout of the ten-sheet Candida utilis workbook. It is not a universal dataset parser. It installs missing Python packages as required: numpy, pandas, openpyxl and matplotlib. The previous run's recorded versions are in the [manifest](../results/summary/manifest.json); matplotlib was not version-recorded. Colab runtime versions can differ.

The uploaded notebook retains the original code unchanged; stored cell outputs and transient Colab output metadata were cleared for publication. The code's Python syntax was checked. The submitted notebook's prior output reports the same source digest and audit counts as the published ZIP; this is not an independently rerun end-to-end test or certification of laboratory data. See the [audit report](../reports/analysis_report.txt) for limitations.
