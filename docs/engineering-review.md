# Engineering review notes

**Review date:** 29 December 2026  
**Scope:** The eight source files in the initial local handover, the committed Fabric notebook and the two supplied Gold SQL scripts.  
**Execution status:** Static source review plus review of two supplied Fabric UI captures. The captures show one successful pipeline run and the semantic-model table/relationship view. No fresh pipeline run, notebook rerun, Warehouse query, model edit or report refresh was performed as part of this source review.

These findings are intended to guide the next hardening pass. They are not claims that the project has failed in production.

## Strengths observed

- The notebook performs field-level profiling and explicit standardisation rather than simply renaming columns.
- Product, sub-product, issue and sub-issue values receive contextual mappings.
- ZIP-code processing preserves the field as text, handles selected leading-zero prefixes and masks five-digit values.
- The free-text complaint narrative is removed before the curated Silver table is saved.
- Date-sequence failures are tagged and written to a separate Delta quarantine table.
- The Gold model has a complaint fact table and seven descriptive dimensions.
- The Gold SQL includes row-count, date-key and fact-key validation queries.

## Findings to resolve

### 1. Date null handling is incomplete

The notebook defines the date-sequence quarantine as rows where date_sent_to_company < date_received. The accepted Silver DataFrame uses date_sent_to_company >= date_received.

Rows with a null received or sent date satisfy neither comparison. They therefore do not enter the current date-sequence quarantine and are also excluded from the accepted Silver DataFrame. Add explicit rules for:
- Null received date.
- Null sent date.
- Unparseable received date.
- Unparseable sent date.
- Sent date earlier than received date.

The resulting rejected rows should carry a stable rule code and reason, and the accepted + quarantined + separately classified populations should reconcile to the Bronze input count.

### 2. The sent-date null profiling expression references the wrong source column

In the notebook's date_sent_check expression, the null count is calculated against Date received, even though the check is intended to profile Date sent to company. Change that expression to reference the sent-date source column and rerun the profiling cell.

### 3. ZIP validation changes values but is not a complete reject ledger

The notebook converts some unresolved ZIP formats to null and masks five-digit values as a three-character prefix followed by XX. Keep a before/after count by ZIP rule and state, and retain an explicit reason/status if invalid ZIP values need to be audited. Verify that the selected state/prefix allowlist is supported by the included reference workbook and that exceptions are documented.

### 4. Gold response-column spelling

The Gold DDL and load procedure currently use the name company_public_repsonse (misspelling of response). The two scripts are internally aligned, but the column name should be corrected before treating the schema as a stable public interface. If the Warehouse object has already been deployed, apply a coordinated migration rather than only editing the DDL.

### 5. Gold loading is a destructive full refresh

The stored procedure truncates the fact and dimension tables before reloading them. It is a full-refresh batch design, not incremental loading. The supplied procedure does not include an explicit transaction or a recovery strategy around the truncate-and-reload sequence. Validate the supported transaction pattern for the target Fabric Warehouse and make failures recoverable before using this as a production load.

### 6. Dimension joins can affect fact reconciliation

The fact insert uses inner joins from Silver to every dimension. A Silver record that does not match a dimension combination will not be inserted into the fact. Turn the supplied reconciliation queries into an explicit release gate: compare accepted Silver rows, fact rows and distinct complaint IDs; identify unmatched source records by dimension; and fail the load when unexplained differences remain.

### 7. Semantic definitions need an auditable contract

Before publishing headline report KPIs as verified, document the measure formulas and denominators for:
- Total complaints.
- Timely response percentage.
- Consumer dispute percentage.
- Average days to send.

Validate their behaviour under the State and Year slicers and reconcile them to SQL queries over the Gold tables. The screenshot values are visual evidence only until this reconciliation is recorded.

### 8. Workspace definitions are not yet represented in the repository

The supplied Fabric captures now show:
- One pipeline run with overall status **Succeeded** and all five listed activities succeeded.
- The semantic model in viewing mode, with `fact_complaint`, seven dimension tables, `_measures` and four named measures visible.

See [fabric-workspace-evidence.md](fabric-workspace-evidence.md) for the exact observed objects and limitations. These screenshots are operational/UI evidence only. The pipeline item definition and settings, full semantic-model metadata (including relationship properties and DAX expressions), and editable report export are still not represented in the repository. Export them from Fabric/Power BI Desktop and review them before making configuration or KPI-correctness claims.

## Recommended order

1. Correct and reconcile date handling, including the sent-date null profiling expression.
2. Make quarantine and ZIP-quality outcomes countable and auditable.
3. Fix the Gold response-column spelling using a coordinated schema change if already deployed.
4. Harden full-refresh recovery and add explicit unmatched-dimension checks.
5. Export the pipeline definition, semantic model PBIP/TMDL and editable report; document the KPI definitions and reconcile them to Gold SQL. The successful run and visible model structure are now recorded, but the screenshots do not replace these exports.

## Notebook output handling

The first repository commit included a downloaded notebook with saved execution outputs and widget state. The current branch replaces it with a portable notebook under notebooks/ with code cells retained and outputs cleared. Deleting the original file from the current branch does not remove that earlier version from Git history. If the old output-bearing version must be removed from all repository history, rewrite the repository history (for example, with git-filter-repo) and force-push the cleaned history after coordinating the local clone.
