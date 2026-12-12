# Reproduction Package

## Directory structure

```text
reproduction_package/
|-- README.md
|-- requirements.txt
|-- package_manifest_sha256.csv
|-- data/
|   |-- gpr_index_source.xls
|   |-- market_controls_source.xlsx
|   |-- wti_futures_source.xlsx
|   `-- wti_spot_source.xls
|-- analysis_inputs/
|   |-- analysis_config.json
|   |-- frozen_analysis_inputs.xlsx
|   `-- frozen_extraction_prompt_v4.txt
|-- scripts/
|   |-- run_reproduction.py
|   |-- analysis/
|   `-- core/
`-- results/
    `-- research_results.xlsx
```

## Contents

- `data/`: Source observations for WTI spot and futures prices, market control variables, and the Geopolitical Risk Index.
- `analysis_inputs/`: Frozen analysis inputs, analysis configuration, and the event-extraction prompt.
- `scripts/run_reproduction.py`: Entry point for the reproduction workflow.
- `scripts/analysis/`: Scripts for forecasting, hedge-ratio mapping, factorial comparisons, transmission analysis, geopolitical-risk analysis, event-information ablation, and parameter sensitivity analysis.
- `scripts/core/`: Shared data-path utilities and DKA decision logic.
- `results/research_results.xlsx`: Consolidated analysis results.
- `requirements.txt`: Python dependency versions.
- `package_manifest_sha256.csv`: Relative paths, file sizes, and SHA-256 checksums for the package files, excluding the manifest itself.
