# CFPB Consumer Complaint Analytics — Handover Guide

**Handover status:** Ready for technical review and portfolio demonstration  
**Platform:** Microsoft Fabric  
**Repository:** https://github.com/viradidi/cfpb-consumer-complaint-analytics  
**Handover evidence captured:** 30 December 2026

## 1. Solution overview

This project implements an end-to-end consumer complaint analytics workflow in Microsoft Fabric. It ingests a historical CFPB complaint dataset, transforms and standardises complaint records with PySpark, builds a dimensional Gold reporting layer in a Fabric Warehouse, and exposes the results through a Direct Lake semantic model and Power BI report.

The GitHub repository is the engineering handover pack. The Fabric workspace is the live execution environment.

**Live Fabric item supplied for handover:**  
https://app.fabric.microsoft.com/links/W4UcaxtUPD?ctid=dc78956f-8c91-443d-bc5f-b2fa60afcac3&pbi_source=linkShare

The shared link is tenant-scoped. A reviewer or receiving engineer must sign in with an account that has the required workspace/item permissions. The repository and its captured evidence remain available independently of that live workspace link.

## 2. Architecture and processing flow

1. **Source:** Historical Consumer Complaints dataset, referenced in the README.
2. **Bronze:** Source CSV landed in the Lakehouse at `Files/bronze/consumer_complaints/Consumer_Complaints.csv`.
3. **Silver:** Fabric PySpark notebook parses dates, standardises product/issue taxonomies and company/location fields, applies ZIP handling, minimises complaint-narrative exposure, and writes curated and quarantine Delta tables.
4. **Gold:** Fabric Warehouse DDL and stored procedure create/load a complaint fact table and seven dimensions.
5. **Consumption:** Direct Lake semantic model relates the fact and dimensions and exposes measures used by the Power BI report.
6. **Orchestration:** Fabric pipeline sequences ingestion, Bronze-to-Silver processing, SQL endpoint refresh, Gold loading and semantic-model refresh.

See [the architecture diagram](../architecture/cfpb-architecture.svg) and [the README](../README.md) for the solution detail.

## 3. Captured implementation evidence

### Pipeline execution

The supplied Fabric run capture shows overall **Succeeded** status and all five activities succeeded:

- `RUN_Ingest_CFPB_Complaints`
- `RUN_Bronze_To_Silver`
- `REFRESH_LH_SQL_ENDPOINT`
- `RUN_Load_Gold`
- `REFRESH_SM_CFPB_Complaints`

![Successful Fabric pipeline run](evidence/pipeline-run-succeeded.webp)

This is a captured successful run, not a claim about every historical or future run.

### Semantic model

The captured Direct Lake model view shows `fact_complaint`, seven dimensions (`dim_date`, `dim_product`, `dim_issue`, `dim_company`, `dim_location`, `dim_channel`, `dim_response`) and the `_measures` table. The visible measures include Avg Days to Send, Complaints by Sent Date, Consumer Dispute %, and Timely Response %.

![Direct Lake semantic-model structure](evidence/semantic-model-diagram.webp)

### Report

The report experience is described in the README and is available through the live Fabric item link above, subject to tenant permissions. The report presents complaint volume, product/company breakdowns, response timeliness, disputes, days to send, and State/Year filtering.

## 4. Repository contents

The handover repository includes:

- Sanitised Fabric PySpark notebook source, with saved execution outputs and widget state cleared.
- Gold schema/table DDL and full-refresh Gold load stored procedure, including SQL validation queries.
- Product/sub-product and issue/sub-issue mapping references.
- ZIP/state reference material.
- Logical architecture diagram.
- Successful pipeline-run and semantic-model screenshots.
- README and source-level engineering review.

The raw complaint CSV and live OneLake table contents are not committed to GitHub. The README identifies the historical dataset source and the expected Bronze landing path.

## 5. Operational access

For a reviewer or receiving engineer to inspect and operate the live implementation:

1. Provide access to the Fabric workspace and relevant Lakehouse, Warehouse, pipeline, semantic model and report items.
2. Confirm the recipient's tenant account and licensing/capacity entitlement support the required Fabric and Power BI experiences.
3. Use the shared Fabric link as a navigation shortcut; the link itself does not grant workspace permissions.
4. Use this repository for the notebook/SQL source, architecture, data-reference materials and evidence captures.

## 6. Fabric trial-expiry contingency

The Fabric trial is a temporary capacity, not a permanent hosting plan. Microsoft currently documents a standard 60-day trial. When it expires, access to the trial capacity is revoked and workspaces assigned to it are moved to Power BI Pro. Non-Power BI Fabric items (including notebooks, pipelines, Lakehouses and Warehouses) become inactive unless the workspace is reassigned to a paid Fabric F or Power BI Premium P capacity. Microsoft states that the content remains in OneLake for **14 days after trial expiration**, during which reassignment to an eligible capacity can restore access.

Practical implications for this project:

- The GitHub handover pack, source files, architecture, documentation and screenshots are independent of the Fabric trial and remain accessible in the repository.
- The live Fabric items may become inaccessible/inactive when the trial expires. The shared Fabric link should not be represented as a permanent public demo endpoint.
- To keep the live implementation running, assign the workspace to an eligible paid F/P capacity before expiry, or restore it by reassignment within Microsoft's documented 14-day post-expiry window.
- The GitHub repository is not a backup of the actual OneLake Bronze/Silver/Gold data. If long-term data preservation is required, retain an approved external copy of the source input and any required curated outputs outside the trial workspace.
- If no paid capacity will be used, the project can still be presented as a completed portfolio implementation using the repository, architecture, source code and captured evidence. Do not promise an always-on live demo after the trial ends.

Microsoft reference: [Fabric trial capacity — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).

## 7. Scope and disclosed engineering notes

This handover represents the implemented portfolio solution and the state evidenced in the Fabric workspace. It is not a claim of a continuously hosted production service or an independent audit of every data-quality rule and KPI formula.

The source-level review in [engineering-review.md](engineering-review.md) records technical considerations for a future maintainer, including date-null classification, ZIP auditability, full-refresh recovery, dimension-join reconciliation and KPI definition checks. These are transparently disclosed handover notes; they do not change the fact that the implemented workspace solution and its evidence are being handed over.

## 8. Suggested handover acceptance

A reviewer can accept the handover by confirming:

- The repository and its source/reference assets are accessible.
- The architecture and processing flow are understandable.
- The successful pipeline-run evidence and semantic-model evidence are visible.
- Workspace access is granted where live inspection is required.
- The trial-expiry contingency and the distinction between GitHub artifacts and live OneLake data are understood.

