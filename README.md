# End-to-End Azure Data Factory (ADF) Enterprise Data Pipeline

An end-to-end, 100% pure **Azure Data Factory (ADF)** data engineering project covering hybrid on-premises ingestion, modern incremental loading, Medallion Architecture transformations via Mapping Data Flows, automated failure alerting, and CI/CD deployment.

## Architecture
<img width="1280" height="720" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/5531ffcc-d69d-4f86-af25-1041f1223d06" />


## Tech Stack
- **Orchestration & ETL:** Azure Data Factory (`Parent Pipeline`, Mapping Data Flows)
- **Hybrid Connectivity:** Self-Hosted Integration Runtime (SHIR)
- **Storage & Databases:** Azure Data Lake Storage Gen2 (ADLS), Azure SQL Database
- **Alerting & Automation:** Azure Logic Apps, ADF Triggers
- **DevOps & Version Control:** Azure DevOps / GitHub (ARM Templates, Feature Branching, PR Workflows)

## Key Features Implemented
1. **Hybrid & Multi-Source Ingestion:** Configured a Self-Hosted Integration Runtime (SHIR) (`onprem_ingestion`) to migrate local on-premises files alongside dynamic REST API (`API_ingestion`) and Azure SQL (`SQLtoDatalake`) pipelines.
2. **Modern Incremental Loading:** Built metadata-driven incremental ingestion pipelines into ADLS Gen2 without relying on traditional watermark tables.
3. **Medallion Transformations (No-Code):** Designed Bronze, Silver (`DataTransformation`), and Gold (`DataServing`) layers natively using ADF Mapping Data Flows (derived columns, joins, CDC upserts, aggregations, and window ranking).
4. **Production Monitoring & Alerting:** Integrated Azure Logic Apps via Web Activities (`FailureAlerts`) to trigger automated email notifications on pipeline failures.
5. **CI/CD Governance:** Managed development via feature branches, pull requests, and automated ARM template deployments across environments.

## Repository Contents
- `/architecture` – End-to-end project architecture diagram.
- `/arm_templates` – Exported ADF factory definitions (`ARMTemplateForFactory.json` & parameters).
- `/screenshots` – Execution proofs for SHIR status, Parent Pipeline, and Silver/Gold Mapping Data Flows.
