# Pakistan solar and energy open data

Measured, portfolio-level and anonymised figures from two production energy platforms run by **Wattey Energy** (formerly BijliBachao.pk) in Pakistan. The main published version, with charts and full explanations, is on [alioahmed.com/data](https://alioahmed.com/data); this repository holds the same CSV files in a machine-readable package.

No site, customer or meter names are included.

## Datasets

| File | Platform | What it covers | Read date |
|---|---|---|---|
| [`data/spc-performance-observations-2026-08.csv`](data/spc-performance-observations-2026-08.csv) | Wattey Solar Performance Cloud (SPC) | String-level solar health across 94 sites, 118 inverters and ≈4.6 MW recorded: 906 PV strings monitored, 582 scored on the settled day | 25 Aug 2026 (scores: settled day 24 Aug 2026) |
| [`data/wattey-production-observations-2026-08.csv`](data/wattey-production-observations-2026-08.csv) | WattEY industrial energy monitoring | 1.92 GWh net measured across 43 meters and 19 organisations over 284 days: peak-hour exposure, solar offset, load factor, overnight and weekend use, monthly energy | 25 Aug 2026 (pinned cutoff) |

Full page for each: [SPC data](https://alioahmed.com/data/spc-performance) · [WattEY data](https://alioahmed.com/data/wattey-production)

## Columns (both files)

| Column | Type | Meaning |
|---|---|---|
| `category` | text | Group of the figure, for example `scale`, `strings`, `faults`, `peak-hour exposure`, `solar offset` |
| `metric` | text | What is measured |
| `value` | text | The figure. Numeric where measured; `not available` where the platform cannot compute it |
| `unit` | text | `count`, `percent`, `kW`, `kWh`, `MWh`, `days` and similar |
| `notes` | text | Definition, time window or caveat for the figure |

The machine-readable schema is in [`datapackage.json`](datapackage.json) ([Frictionless Data Package](https://specs.frictionlessdata.io/data-package/)).

## How to read the figures

- **SPC string performance is peer-relative, not a performance ratio.** Each string is compared with its neighbours on the same inverter, under the same sky; 100% means it matches its peers. SPC had no irradiance sensors in this read and computed no performance ratio.
- **SPC capacity is capacity monitored by the platform, not capacity installed by Wattey Energy.** It is stated as "recorded" because some sites are under-recorded.
- **SPC fault categories** use the IEC 62446-1 test vocabulary.
- **WattEY energy is net:** grid import minus solar export, which is what a site is billed on.
- Figures are a point-in-time read; later figures may differ.

## Licence and citation

Data licensed under [CC BY 4.0](LICENSE). Please credit: *Ali Ahmed, Wattey Energy open data (2026), alioahmed.com/data.* Citation metadata: [`CITATION.cff`](CITATION.cff).

## How this repository was made

Packaged with AI-assisted development (Claude Code). The figures come unchanged from the CSV files published on alioahmed.com.
