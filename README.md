# CFPB Consumer Complaint Analytics

An independent Microsoft Fabric analytics engineering project that transforms a historical Consumer Financial Protection Bureau (CFPB) complaint dataset into curated complaint-level data and a dimensional reporting layer.

**Project status:** The Fabric implementation is present in the workspace. This repository contains the Bronze-to-Silver notebook source, Gold SQL scripts and reference assets. A successful pipeline run and the semantic-model structure have now been captured and documented in [Fabric workspace evidence](docs/fabric-workspace-evidence.md); the pipeline definition, semantic-model definition and editable report still need to be exported for source control.

## Business objective

Provide an analytical view of consumer complaint patterns, including:

- Complaint volume over time.
- Complaint mix by product, sub-product, issue and company.
- Geographic differences by state.
- Company response timeliness.
- Consumer disputes and days taken to send complaints to companies.

The report screenshot shared during the project handover shows KPI cards for total complaints, timely response, consumer disputes and average days to send, along with state/year filters, product and company rankings, and time-series visuals. The displayed values are presentation evidence only; they have not yet been independently reconciled to the semantic model and Gold tables from exported report/model definitions.

## Architecture

![CFPB Consumer Complaint Analytics architecture](architecture/cfpb-architecture.svg)

The diagram distinguishes implementation components found in the GitHub handover from Fabric workspace items that still need to be exported. It is a logical solution diagram, not a claim that every workspace artifact is already versioned here.

## Implemented data flow

### 1. Source and Bronze landing

The project uses the historical [Consumer Complaints dataset on Kaggle](https://www.kaggle.com/datasets/sebastienverpile/consumercomplaintsdata). The Bronze-to-Silver notebook reads a CSV already landed in a Fabric Lakehouse at:

- `Files/bronze/consumer_complaints/Consumer_Complaints.csv`

The input file itself is not committed to this repository. The notebook execution output recorded **903,983 rows and 18 columns** in the Bronze DataFrame.

### 2. Bronze-to-Silver transformation

The Fabric PySpark notebook is located at `notebooks/nb_bronze_to_silver_cfpb_complaints.ipynb`. Its source includes the following processing:

- Reads the CSV with header, inferred schema and multiline/quoted-field handling.
- Parses received and sent dates into date columns.
- Separates records with a sent date earlier than the received date into a date-sequence quarantine DataFrame.
- Standardises product, sub-product, issue and sub-issue labels using explicit Spark conditional mapping rules.
- Normalises company names by replacing non-breaking spaces, collapsing repeated whitespace, trimming and normalising curly apostrophes.
- Standardises state values and validates ZIP-code formats, including selected leading-zero cases and ZIP-prefix masking.
- Trims and renames submission channel, consent, public-response, consumer-response, timely-response and dispute fields.
- Drops the free-text complaint narrative from the curated Silver output.
- Writes curated Delta tables to `silver.consumer_complaints` and `silver.consumer_complaints_quarantine`.
- Exports the curated Silver table to a CSV folder under `Files/exports/consumer_complaints_full`.

The saved notebook execution output recorded **896,931 rows** exported from `silver.consumer_complaints`. This is a historical execution result in the supplied notebook, not a fresh rerun performed during repository preparation.

### 3. Gold dimensional model

The two SQL scripts define a dimensional reporting layer in the Fabric Warehouse:

| Object | Purpose |
|---|---|
| `gold.dim_date` | Calendar attributes used for received and sent dates |
| `gold.dim_product` | Product and standardised product attributes |
| `gold.dim_issue` | Issue and standardised issue attributes |
| `gold.dim_company` | Company name and cleaned company name |
| `gold.dim_location` | State and ZIP code |
| `gold.dim_channel` | Complaint submission channel |
| `gold.dim_response` | Company responses, timeliness, dispute and consent attributes |
| `gold.fact_complaint` | Complaint-level fact with date and dimension keys, days to send and complaint count |

The Gold load procedure creates a date dimension over the minimum and maximum of the received/sent dates, loads distinct dimension combinations from Silver, and inserts fact rows by joining Silver to the generated dimension keys.

The supplied procedure uses a **full-refresh pattern**: it truncates the Gold tables before reloading them. It is not an incremental/CDC load. The script also includes SQL checks for Silver-to-fact row reconciliation, distinct complaint IDs, date-key coverage, negative days-to-send, table row counts and null fact keys.

## Data quality and handling notes

The notebook contains several useful controls, but the current source should not be described as a fully comprehensive data-quality framework yet:

1. **Date-sequence quarantine:** records where sent date is earlier than received date are assigned `dq_status`, `dq_rule` and `dq_reason`, then written to the quarantine Delta table.
2. **Null dates need explicit handling:** the Silver filter uses sent date greater than or equal to received date. Rows with either date null do not satisfy that predicate, and the current quarantine filter only captures the reverse-date condition. Add an explicit null-date rule before claiming every rejected row is accounted for.
3. **ZIP handling:** the notebook applies state/prefix-specific checks to selected leading-zero ZIP values, nulls unresolved invalid patterns, and masks valid five-digit ZIP codes to a three-digit prefix plus `XX`.
4. **Narrative minimisation:** the raw consumer complaint narrative is profiled and then dropped before the curated Silver table is written.
5. **Gold load safety:** the stored procedure truncates and reloads multiple tables without an explicit transaction in the supplied script. Add failure-safe transaction/recovery handling before treating the load as production-hardened.
6. **Fact reconciliation:** the fact insert uses inner joins to all dimensions, so unmatched Silver rows can be absent from the fact. Use the supplied reconciliation queries as a release gate and investigate any differences.
7. **SQL naming:** the supplied Gold scripts spell the response dimension column as `company_public_repsonse`. The DDL and load procedure are internally aligned, but this typo should be corrected with a coordinated schema change before the column becomes a stable interface.
8. **Profiling expression:** the notebook's sent-date null profiling expression currently checks the received-date source column. Correct this and rerun the profiling cell.

## Fabric workspace evidence

### Successful pipeline run

![Fabric pipeline run showing all five activities succeeded](docs/evidence/pipeline-run-succeeded.webp)

### Direct Lake semantic model

![Fabric semantic-model relationship diagram](docs/evidence/semantic-model-diagram.webp)

A Fabric workspace capture now records one **Succeeded** pipeline run across all five activities, including ingestion, Bronze-to-Silver transformation, SQL endpoint refresh, Gold loading and semantic-model refresh. A second capture shows the semantic model in viewing mode with the complaint fact table, seven dimensions, a `_measures` table and four named measures. See [docs/fabric-workspace-evidence.md](docs/fabric-workspace-evidence.md) for the exact observed items and evidence limitations.

These captures establish the visible workspace state, not the complete pipeline configuration, model metadata, DAX logic or data reconciliation. Exportable definitions and query-level checks are still required for those claims.

## Report experience

The report screenshot shared during handover shows:

- KPI cards: total complaints, timely response percentage, consumer dispute percentage and average days to send.
- State and year slicers.
- Top products by complaint volume.
- Top companies by complaint volume.
- Timely-response percentage over time.
- Total complaints over time.

The report screenshot displayed 896.9K total complaints, 97.3% timely response, 19.3% consumer disputes and 3.9 average days to send. These are screenshot readings, not independently verified KPI definitions or reconciled measures. Add a report screenshot and the exported model/report assets under `evidence/` when available.

## Repository contents

| Path | Description |
|---|---|
| `notebooks/nb_bronze_to_silver_cfpb_complaints.ipynb` | Fabric PySpark Bronze-to-Silver notebook; saved outputs cleared for safer source control |
| `01_create_gold_tables.sql` | Gold schema and table DDL |
| `02_Create_SP_Load_Gold.sql` | Full-refresh Gold load procedure and validation queries |
| `All_Current_Product_Subproduct_Mappings.csv` | Product/sub-product reference mapping |
| `All_Current_Issue_Subissue_Mappings.csv` | Issue/sub-issue reference mapping |
| `201704_cfpb_Summary_of_Product_and_Sub-product_Changes.pdf` | CFPB taxonomy-change reference |
| `zip_code_and_state_abbreviations.pdf` | ZIP/state reference document |
| `ZIP_Prefix_Checks.xlsx` | ZIP-prefix validation/reference workbook |
| `architecture/cfpb-architecture.svg` | Editable logical architecture diagram |
| `docs/fabric-workspace-evidence.md` | Captured successful pipeline run and semantic-model structure, with verification limits |

## Taxonomy and source references

The included [CFPB Summary of Product and Sub-product Changes (April 2017)](https://files.consumerfinance.gov/f/documents/201704_cfpb_Summary_of_Product_and_Sub-product_Changes.pdf) documents a historical taxonomy change. The CFPB notes that original selections are retained as submitted, so category values from different periods should not be treated as equivalent without an explicit, auditable mapping.

- [Kaggle — Consumer Complaints dataset](https://www.kaggle.com/datasets/sebastienverpile/consumercomplaintsdata)
- [CFPB — Summary of Product and Sub-product Changes](https://files.consumerfinance.gov/f/documents/201704_cfpb_Summary_of_Product_and_Sub-product_Changes.pdf)
- [CFPB — Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)

## Engineering review

A source-level review with prioritised remediation items is available in [docs/engineering-review.md](docs/engineering-review.md). It distinguishes verified implementation details from issues that still need a Fabric rerun or workspace export.

## Reproduction outline

This repository contains source artifacts, not a complete one-click Fabric deployment package. To reproduce the implementation:

1. Create or select a Fabric workspace and attach a Lakehouse as the notebook's default Lakehouse.
2. Place the historical complaint CSV under `Files/bronze/consumer_complaints/Consumer_Complaints.csv`.
3. Review the notebook's source and parameters, then run it in Fabric.
4. Confirm the Silver and quarantine Delta tables and capture current quality/reconciliation results.
5. Create the target Warehouse and execute `01_create_gold_tables.sql`.
6. Review and execute `02_Create_SP_Load_Gold.sql`; verify that fact rows reconcile to the accepted Silver population.
7. Export the Fabric pipeline definition, semantic model definition and Power BI report to this repository; document refresh dependencies, relationships, measures and deployment steps.

Workspace IDs, credentials, connection strings and environment-specific secrets must be supplied securely in the target environment. Never commit tokens, passwords, private complaint extracts or local environment files.

## Remaining portfolio evidence

The following should be added after export from the Fabric workspace:

- Pipeline definition and configuration export; a successful run is now captured, but failure/retry/recovery behaviour still needs evidence.
- Semantic-model PBIP/TMDL export to inspect complete relationships, DAX formulas and storage mode beyond the visible model screenshot.
- Editable Power BI report project and report-page screenshots committed to the repository.
- Current Gold validation outputs and Silver-to-Gold/KPI reconciliation evidence.
- DEV-to-PROD promotion/deployment evidence, if that workflow is implemented.

**Project type:** Independent portfolio project  
**Primary platform:** Microsoft Fabric  
**Author:** Isaiah Nyakundi
