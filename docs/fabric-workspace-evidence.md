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

## 3. Live workspace handover

The working pipeline, Lakehouse/Warehouse processing, Direct Lake semantic model and report are operated in the Fabric workspace. The shared workspace item link is included in the README and [handover guide](handover-guide.md). Access depends on the recipient's Microsoft tenant permissions and the workspace's capacity entitlement.

A self-contained PBIX model/data download is not required for this Direct Lake handover. PBIP/TMDL and pipeline-definition exports may be added later if a receiving engineer needs to maintain the model or pipeline definitions from source control.

## 4. Handover interpretation

The captures supplement the committed notebook, Gold SQL scripts, architecture diagram, source references and engineering review. Together these provide the GitHub-facing handover pack and an auditable record of the visible Fabric workspace state.

The screenshots are intentionally evidence captures rather than substitutes for the live items. A recipient who needs to interact with the solution should use the shared Fabric link after being granted workspace/item access. A recipient who only needs to review the implementation can use the repository's source, documentation and screenshots.

## Evidence limitations

The screenshots prove the visible statuses and model objects described above. They do not prove the contents of the pipeline activities, the exact model metadata, successful end-to-end data reconciliation or production readiness. Those require exported definitions and query-level evidence.
