# EcoTrace — private beta

An offline, dependency-free carbon inventory screening and comparison tool. Open `index.html` directly in a modern browser. No server, AI, API credits, upload, telemetry or browser storage. Data is held in the open page only; export a CSV to retain your results.

## Use

Enter a comparable functional unit and the number of these units produced by both scenarios. Add inventory rows using the embedded public material-factor subset or enter a custom activity factor, quantity, unit and source/boundary. Use compatible, non-overlapping boundaries. Calculate and compare kg CO2e per functional unit, then export a breakdown.

The included example uses hypothetical equal masses of steel and aluminium cans with published US EPA factors. Equal mass does not establish equal function or performance.

## Public source and conversion

We credit the US Environmental Protection Agency: *Documentation for Greenhouse Gas Emission and Energy Factors Used in the Waste Reduction Model (WARM)*, version 16, Metals, December 2023, Exhibit 2-11, [original publication](https://www.epa.gov/system/files/documents/2023-12/warm_containers_packaging_and_non-durable_goods_materials_v16_dec.pdf#page=25).

This small manually transcribed subset records the magnitude of the raw-material acquisition and manufacturing emissions avoided by source reduction, including modelled retail transport. WARM expresses this in metric tonnes CO2e per US short ton; for kg CO2e/kg the conversion is magnitude × 1000 / 907.18474. The "current mix" and "100% virgin" figures refer to WARM's stated US modelling assumptions, not generic grades or current global supplier-specific data.

| Model product and mix | Magnitude (metric t CO2e/short ton) |
| --- | ---: |
| Aluminium cans — current mix | 4.80 |
| Aluminium cans — virgin inputs | 10.99 |
| Aluminium ingot — assumed virgin inputs | 7.48 |
| Steel cans — current mix | 3.03 |
| Steel cans — virgin inputs | 3.64 |
| Copper wire — current mix | 6.72 |
| Copper wire — virgin inputs | 6.78 |

For manufacturing operations and regions not covered by this subset, supply your own documented factor with compatible units and scope. No process-specific estimates, waste treatment credits, use phase or other impact categories are inferred. Do not double count transport or manufacturing already included in material factors.

This screening prototype is not a certified LCA, EPD, ISO 14040/14044 study or verified PCF. It does not evaluate functional equivalence or uncertainty.

Additional reading: *A practice-based framework for defining functional units in comparative life cycle assessments of materials*, Journal of Industrial Ecology 26 (2022), 718–730, [DOI](https://doi.org/10.1111/jiec.13218). Informs the comparison basis, not the numerical emission factors.

## Privacy and reproducibility

Only synthetic demonstration inputs and explicitly attributed public factors are included. Never commit private datasets, university lab material, credentials or personal exports. The repository uses an explicit four-file allowlist in .gitignore to reduce accidental data commits. Review any new path before allowing it (Git ignores are not a security boundary). Use input files locally; the app makes no network requests and retains no inputs after reload.

## Development

The application is a self-contained HTML file. `node --test test.mjs` (Node.js 18+) runs numerical tests without dependencies. Its CSP blocks network connections; the source link opens only when clicked.

Keep this beta private; review before adding a public license. Do not commit inventory inputs or private exports.
