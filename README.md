# Data Science & Machine Learning Foundations

A consolidated collection of nine practical learning modules covering the data-science workflow, from problem definition through analysis, modeling, and solution design. These are foundational exercises rather than production systems or independent research projects.

## Modules

| Module | Focus |
|---|---|
| [01 — Business problem framing](01-Business-Problem-Framing/) | Business problem framing |
| [02 — Python data processing](02-Python-Data-Processing/) | Python data processing |
| [03 — Data cleaning and preparation](03-Data-Cleaning-Preparation/) | Data cleaning and preparation |
| [04 — Exploratory data analysis](04-Exploratory-Data-Analysis/) | Exploratory data analysis |
| [05 — Statistical decision support](05-Statistical-Decision-Support/) | Statistical decision support |
| [06 — Feature engineering](06-Feature-Engineering/) | Feature engineering |
| [07 — Predictive modeling](07-Predictive-Modeling/) | Predictive modeling |
| [08 — Customer segmentation](08-Customer-Segmentation/) | Customer segmentation |
| [09 — AI use-case design](09-AI-Use-Case-Design/) | AI use-case design |

## Getting started

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open the selected module's notebook. Each module preserves its original notebook and documentation; modules 02–09 retain the original relative `data/` layout using the same IBM Telco Customer Churn sample dataset. Use the module directory as the working directory or adjust notebook paths as needed. Some historical notebooks may require path or environment adjustments. Outputs are historical learning artifacts, not independently validated benchmark results.

## Dataset and limitations

The modules reuse the IBM Telco Customer Churn sample dataset (7,043 records). Refer to the original provider for attribution and applicable terms before redistribution or reuse. The learning notebooks are preserved as originally published; reported evaluations may use different splits or preprocessing and should not be compared as controlled experiments.

## Consolidation notes

The original repositories remain intact. This collection preserves the nine notebooks, module READMEs, CSV outputs and dataset layout. Standalone PNG exports, empty placeholder files, and local Anaconda database metadata are not included in this migration. Some notebooks retain embedded plots. The originals retain omitted files and their commit histories.
