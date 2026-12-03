# Customer Master Data Management

An end-to-end Python project that demonstrates how Master Data Management (MDM) can consolidate customer information from two CRM systems into a trusted, analytics-ready **Golden Customer Master**.

## What it does

The project simulates the customer-data challenges common after a system migration or acquisition: duplicate records, inconsistent names and locations, invalid contact details, and conflicting attribute values. It applies an MDM workflow to turn those sources into a single customer view.

1. Load two sample CRM source systems.
2. Profile data quality issues and cross-system duplicates.
3. Standardize names, cities, countries, phone numbers, and email-quality flags.
4. Match customers using exact email and name-plus-phone rules.
5. Apply survivorship rules and create golden records.
6. Validate the master data and produce source lineage.
7. Analyze the final master data and generate a report and charts.

## MDM rules

| Area | Rule |
| --- | --- |
| Identity fields | System A is the authoritative source |
| Location | Keep the most recently updated value |
| Annual spend | Keep the highest value |
| Matching | Exact email first, then name + phone |

## Project files

| File | Purpose |
| --- | --- |
| `1.Load_data.py` | Creates the two sample CRM datasets |
| `2.Profile Both Systems and Find the Problems.py` | Profiles completeness, duplicates, and formatting issues |
| `3.Standardize Both Systems.py` | Cleans and standardizes both sources |
| `4.Match and Deduplicate Records Across Both Systems.py` | Resolves customer entities across systems |
| `5.Apply Survivorship Rules and Build the Golden Record.py` | Builds the golden customer master |
| `6.Validate the Master Data and Build a Lineage Map.py` | Validates records and tracks their origins |
| `7.Analyze the Results and Write an MDM Report.py` | Produces metrics, charts, and the final report |

## Requirements

- Python 3.9+
- pandas
- matplotlib

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run the workflow

Run the scripts in numerical order from the repository root:

```bash
python "1.Load_data.py"
python "2.Profile Both Systems and Find the Problems.py"
python "3.Standardize Both Systems.py"
python "4.Match and Deduplicate Records Across Both Systems.py"
python "5.Apply Survivorship Rules and Build the Golden Record.py"
python "6.Validate the Master Data and Build a Lineage Map.py"
python "7.Analyze the Results and Write an MDM Report.py"
```

## Outputs

The workflow generates the following files locally:

- `system_a.csv`, `system_b.csv`, and `customers_raw.csv`
- `system_a_clean.csv` and `system_b_clean.csv`
- `master_customers.csv` — the Golden Customer Master
- `lineage_map.csv` — record-level source lineage
- `mdm_report.txt` — MDM summary and metrics
- `chart_record_origin.png` and `chart_spend_by_segment.png`

## Skills demonstrated

- Master Data Management (MDM)
- Data profiling and quality assessment
- Data cleaning and standardization
- Entity resolution and deduplication
- Survivorship rules and Golden Record design
- Data validation and lineage
- Reporting and visualization with Python

## Author

[Yaswanth](https://github.com/Yaswanth2804)
