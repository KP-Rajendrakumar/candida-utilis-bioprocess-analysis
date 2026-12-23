# Reproducibility check

**Date:** 23 December 2026  
**Result:** The local rerun matched the published analysis outputs within the stated numerical tolerance.

## Test scope

- Executed the Python source from the [published notebook revision](https://github.com/Rajendrakumar10-max/candida-utilis-bioprocess-analysis/blob/7552dacf7662cddb5a15369e6c1fd42749f8142b/notebooks/candida_utilis_bioprocess_analysis.ipynb) using its local command-line entry point, without modifying the analysis code.
- The source workbook matched the repository's raw workbook Git blob and the [published manifest](../results/summary/manifest.json): SHA-256 `0db1575b017cb2eef8a0091bf0c23cde5aba8681a3c774ce835b99268a420f2e`.
- Compared the newly generated archive to the original output archive. The published output files had previously been verified against that archive.
- Both archives passed ZIP integrity checks; all 57 entry names matched, including the unchanged copy of the original workbook.

## Environment

| Package | Published run | Rerun |
| --- | --- | --- |
| Python | 3.13.18 | 3.12.16 |
| NumPy | 2.4.6 | 2.3.5 |
| pandas | 2.2.3 | 2.2.3 |
| openpyxl | 3.1.5 | 3.1.5 |
| Matplotlib | Not recorded | 3.10.8 |

This check did not recreate the exact original environment or execute the Colab interactive upload/download widget. No dependencies were installed or changed for the rerun.

## Comparison results

| Check | Result |
| --- | --- |
| CSV tables | 32/32 matched in row order, column names, shape and values within tolerance; 26 byte-identical |
| CSV cells compared (including headers) | 132,763; 540 tiny numeric differences, zero unmatched cells |
| Largest absolute CSV numeric difference | 3.11 × 10⁻¹⁴ |
| Consolidated workbook | 32/32 worksheets with identical names, shapes and cell values within tolerance |
| Workbook cells compared | 132,763; 481 tiny numeric differences, zero unmatched cells |
| Figures | 21/21 valid PNGs with identical dimensions and decoded RGBA pixels; PNG file bytes differed |
| Analysis report | Byte-identical |
| Raw workbook copy | Byte-identical |
| Manifest | Only Python version, NumPy version and generated timestamp differed |

The value comparison uses exact equality for text and matching blank/other cells; differing finite numeric values match when `math.isclose(a, b, rel_tol=1e-8, abs_tol=1e-8)` is true. All 540 non-identical numeric CSV values occurred in six RSM tables, consistent with floating-point differences between numerical environments. Excel comparisons used cell values, not formatting or ZIP-level metadata. The PNG comparison tested decoded pixels, not byte identity.

## Reproduced scientific audit counts

| Outcome | Published and rerun |
| --- | ---: |
| Calculation checks | 1,698 |
| Matched | 1,629 |
| Discrepancies requiring review | 59 |
| Compatible with possible rounding (unconfirmed) | 8 |
| Not checkable | 2 |
| Quality flags | 103 |
| Figures | 21 |

See the [original audit report](analysis_report.txt) for scientific limitations. Reproducing an analysis does not prove the laboratory data are accurate, resolve the flagged discrepancies, validate the models externally, or establish statistical significance. This is a successful computational reproduction of the published outputs, not independent scientific certification.

The notebook, source workbook and published output contents were not changed during the test. The [analysis guide](../analysis_guide.md) maps generated filenames to their current repository names.
