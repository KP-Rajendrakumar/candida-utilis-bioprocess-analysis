# Data provenance and citation

## Original research dataset

Palcevska, J., Raita, S., Kusnere, Z., & Geiba, Z. (2026). *Experimental dataset on mutant generation, amino acid inhibitor-based screening, and process optimization for enhanced protein and essential amino acid production in Candida utilis* (Version v3) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.19854128

- Researchers: Jelizaveta Palcevska, Svetlana Raita, Zane Kusnere and Zane Geiba (Riga Technical University).
- Source: [Zenodo record 19854128, v3](https://zenodo.org/records/19854128), published 28 April 2026.
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [dataset license notice](LICENSE.md).
- Original published file: `Dataset_Experimental_results_flask_bioreactor_cultivation_mutant_yeast_strain_C_utilis 1.xlsx`.
- Repository copy: [Candida_utilis_raw_dataset.xlsx](raw/Candida_utilis_raw_dataset.xlsx).
- Verified 23 December 2026: published and repository-copy MD5 `68009b617fe1a4c0acf524371e9227bb`; repository-copy SHA-256 `0db1575b017cb2eef8a0091bf0c23cde5aba8681a3c774ce835b99268a420f2e`.

The raw workbook was renamed for clarity and otherwise preserved byte-for-byte. The exact version is cited rather than the latest Zenodo version because newer versions may contain different data.

## Derived analysis

The [V3.0 notebook](../notebooks/candida_utilis_bioprocess_analysis.ipynb) generates table-specific exports, descriptive summaries, calculation checks, exploratory RSM models and figures from the original measurements. The original authors are credited for their experimental dataset. The transformations, analysis and interpretations are part of this independent student portfolio project and are not attributed to or endorsed by the original authors.

- [Structured tables and results](../results/)
- [Scientific audit report](../reports/analysis_report.txt)
- [Computational reproducibility report](../reports/reproducibility_check_v3.md)
- [Analysis manifest](../results/summary/manifest.json)

Use the citation and retain the source license and change notice when reusing the source data or material derived from it. The dataset license does not establish a license for the independent Python code.
