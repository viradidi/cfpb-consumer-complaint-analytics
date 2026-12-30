# Fabric workspace evidence

**Capture date:** 30 December 2026  
**Evidence source:** Screens captured from the CFPB Fabric workspace and supplied for repository review.

This note records what is directly visible in the Fabric evidence. It does not replace exportable pipeline, semantic-model or report definitions.

## 1. Pipeline execution

![Fabric pipeline run showing all five activities succeeded](evidence/pipeline-run-succeeded.webp)

The Fabric pipeline run view shows an overall **Succeeded** status. All five listed activities show **Succeeded**:

| Activity | Observed result |
|---|---|
| `RUN_Ingest_CFPB_Complaints` | Succeeded |
| `RUN_Bronze_To_Silver` | Succeeded |
| `REFRESH_LH_SQL_ENDPOINT` | Succeeded |
| `RUN_Load_Gold` | Succeeded |
| `REFRESH_SM_CFPB_Complaints` | Succeeded |

The visible sequence covers source ingestion, Bronze-to-Silver processing, Lakehouse SQL endpoint refresh, Gold loading and semantic-model refresh. This is evidence of one successful observed run; it does not establish repeatability, retry behaviour, failure recovery, schedule configuration or data reconciliation.

## 2. Semantic-model structure

![Fabric semantic-model relationship diagram](evidence/semantic-model-diagram.webp)

The Fabric semantic-model view is open in **Viewing mode**. The visible table list contains:

- `_measures`
- `dim_channel`
- `dim_company`
- `dim_date`
- `dim_issue`
- `dim_location`
- `dim_product`
- `dim_response`
- `fact_complaint`

The model diagram displays the fact table with the descriptive dimensions and relationship lines. The `_measures` table visibly lists:

- Avg Days to Send
- Complaints by Sent Date
- Consumer Dispute %
- Timely Response %

This confirms the model and these named objects are present in the captured workspace view. The screenshot alone does not verify every relationship's cardinality, active state or filter direction, nor the DAX definitions and KPI denominators.

## 3. Direct Lake export note

The model is using Direct Lake. A self-contained PBIX model/data download is therefore not the right source-control artifact. Export the semantic-model definition as a Power BI Project (PBIP/TMDL) from Power BI Desktop live editing, or provide the TMDL definitions, so that tables, relationships and measures can be reviewed from source.

## 4. Remaining verification

1. Export the pipeline definition and parameters/settings.
2. Export the semantic model definition (PBIP/TMDL) and review relationships, storage mode and DAX measures.
3. Add the editable report project and report-page screenshots.
4. Capture current Silver-to-Gold row reconciliation and KPI-to-Gold SQL validation results.
5. Record deployment/promotion configuration only for environments that have actually been deployed.

## Evidence limitations

The screenshots prove the visible statuses and model objects described above. They do not prove the contents of the pipeline activities, the exact model metadata, successful end-to-end data reconciliation or production readiness. Those require exported definitions and query-level evidence.
