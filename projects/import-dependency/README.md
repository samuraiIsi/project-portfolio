[Back to Project Portfolio](../../README.md)

# Import Dependency & Scenario Analysis

**Sector-Level Economic Scenario Analysis**

This R project estimates the share of sector supply provided by imports in an illustrative EU 2024 dataset. It compares a baseline with three hypothetical scenarios and generates CSV tables, comparison charts and an Excel summary. The inputs are illustrative, and all results are simulated and have no status as official statistics.

## Purpose

Business analysts can use the workflow to explore how changes in imports and domestic production affect a sector's reliance on imports and identify which sectors' indicators move the most under each set of assumptions.

### Import dependency indicator

For each sector, **import dependency (%) = 100 × imports / (domestic production + imports)**. The denominator is total supply as defined in this project. A value of 40% means imports account for 40% of that sector's modelled supply. A move from 40% to 45% is an increase of 5 percentage points.

### Scenario assumptions

Each scenario starts from the same baseline. The script applies the configured percentage changes to each sector's imports and production, recalculates the indicator and compares it with the baseline in percentage points.

| Scenario | Imports | Domestic production | Effect on import share |
| --- | ---: | ---: | --- |
| S1 · Higher imports and lower production | +10% | −5% | Imports account for a larger share of supply. |
| S2 · Larger increase in imports | +25% | −5% | The larger import increase raises the share further than in S1. |
| S3 · Lower imports and higher production | −10% | +3% | Imports account for a smaller share of supply. |

## Technologies and Methods

- **R and CSV** for input validation, indicator calculation, baseline comparisons and bar charts.
- **YAML** for configuring scenario assumptions independently of the analysis script.
- **Excel (`openxlsx`)** for the consolidated summary and the three sectors with the largest absolute change in import share per scenario.

## Project Resources

- [Source repository](https://github.com/samuraiIsi/baseline-scenarios-r)
- [Scenario configuration](https://github.com/samuraiIsi/baseline-scenarios-r/blob/main/config/scenario.yaml)
