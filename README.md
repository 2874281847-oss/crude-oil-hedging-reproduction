# Reproduction Package

Supporting material for “Designing Domain Knowledge Encoding with Large Language Models: A Crude Oil Hedging Decision System”, submitted to *Information Technology and Management*. This copy is anonymized for peer review.

## Data and inputs

`data/` contains the source observations used in the study: WTI futures, WTI spot prices, market control series, and the daily Geopolitical Risk Index (GPR). The GPR workbook is the daily Recent GPR series released by Caldara and Iacoviello: https://www.matteoiacoviello.com/gpr.htm. The market workbooks retain the supplied source format. A last-saved-by account was removed from the spot workbook's file properties for anonymous review; its workbook data stream is unchanged. Source hashes recorded in the frozen configuration refer to the original sources, while the package manifest records the files supplied here.

`analysis_inputs/frozen_analysis_inputs.xlsx` contains the frozen analysis tables, including structured event features, risk forecasts, conditional moments, and evaluation ledgers. `analysis_inputs/analysis_config.json` contains the selected KFE model asset, frozen selection and inference protocols, table mappings, source hashes, and values used to restore spreadsheet precision. `analysis_inputs/frozen_extraction_prompt_v4.txt` is the original extraction prompt; its SHA-256 is `7f3f14e58a0a1621340dc4338a51881e3e9ba050039a02ec40e9c87571d2d658`.

`scripts/` contains the analysis scripts used for the reported manuscript results. `results/research_results.xlsx` consolidates the corresponding result tables.

## Reproduction

The entry point was checked with Python 3.12 and the exact dependency versions in `requirements.txt`. Install those dependencies, then run from this directory:

```powershell
python -m pip install -r requirements.txt
python scripts/run_reproduction.py
```

The scripts use the frozen analysis inputs and do not query external services. They check the selected KFE candidate and model hash, run the forecasting, mapping, factorial, transmission, GPR, ablation, and sensitivity analyses, and regenerate `results/research_results.xlsx`. The entry point overwrites that result workbook, removes intermediate CSV/JSON/Markdown files from `results/`, and refreshes `package_manifest_sha256.csv`. Run a copy of the package if you wish to preserve the supplied files unchanged. The regenerated workbook groups some tables differently and includes additional bootstrap rows; the corresponding numerical results agree with the supplied workbook.

## Scope

This package reproduces the historical analysis from frozen inputs. It does not repeat source-document collection or external LLM extraction, or rebuild the supplied conditional-moment forecasts from source documents. Full original extraction responses and source archives are retained separately by the authors and are available on request. The evaluation period had been examined in prior project analyses; these results should not be interpreted as an untouched prospective holdout.

Use and redistribution of third-party data remain subject to the respective providers' terms. `package_manifest_sha256.csv` records the relative path, byte count, and SHA-256 of each supplied file except the manifest itself.
