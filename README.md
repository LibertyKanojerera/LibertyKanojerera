# Libert Kanojerera

**Data & Analytics Engineer · Data Governance · Healthcare & Pharmaceutical Supply Chain**

I build data platforms people can trust: from source APIs and databases, through tested and reconciled pipelines, to the dashboards and models that decision-makers use.

For sixteen years I built and ran the information systems behind Zimbabwe's national public health supply chains. That work included integrating four national systems over HL7/FHIR across 1,800+ health facilities, an eLMIS now used at 1,200 facilities, an ERP upgrade to Dynamics 365 Business Central, and the logistics software behind a program that won a Grand Prize in the inaugural USAID Science & Technology Pioneers Prize.

I'm completing a STEM-designated **MS in Business Analytics & Artificial Intelligence** at American University's Kogod School of Business (December 2026). I also hold an MBA and a BSc in Electrical Engineering.

- **Looking for:** data engineering, analytics engineering, AI/ML engineering and data or solutions architecture roles, especially in healthcare, life sciences, pharma and consulting
- **Based in:** Arlington, VA (Washington, DC area)
- **Portfolio site:** [libertykanojerera.github.io](https://libertykanojerera.github.io) · [Résumé (PDF)](https://libertykanojerera.github.io/Libert_Kanojerera_Resume.pdf)
- **Contact:** [LinkedIn](https://www.linkedin.com/in/kanojerera) · kanojerera@gmail.com

---

## Featured projects

### [PAH Analytics Platform: AWS, dbt and Dagster](https://github.com/LibertyKanojerera/pah-platform-snowflake-dbt-dagster) *(in progress)*

An analytics platform for Pulmonary Arterial Hypertension therapies, rebuilt on AWS and dbt from an earlier Azure Databricks version. It uses public CMS Medicare Part D data and a synthetic patient cohort.

- **Ingestion:** Python ingestion from three source types: a paginated CMS REST API, the rate-limited NPPES registry (token-bucket throttling), and Postgres extracted incrementally on a watermark. It lands provenance-stamped Parquet on S3 behind commit manifests. Integration tests rerun every load to prove it is idempotent.
- **Modeling:** 14 dbt models on DuckDB, including a Type 2 prescriber dimension and two incremental facts.
- **Testing:** 188 data tests and 11 unit tests reconcile every layer from landing to marts. Singular tests encode the bounds on CMS beneficiary suppression, and `dbt_expectations` tests catch distribution drift. Mutation checks prove the key tests fail when the models break.
- **Orchestration:** Dagster software-defined assets. Four extraction assets, one per landing table, feed the dbt models through `dagster-dbt`, with lineage read from the dbt manifest rather than kept by hand. 146 of the dbt tests run as asset checks, and versioned instance config queues runs one at a time around DuckDB's single-writer limit.
- **Infrastructure:** Terraform for S3, IAM and Secrets Manager. GitHub Actions authenticates to AWS through OIDC federation, so CI holds no long-lived credentials.
- **Documentation:** architecture decision records for every non-obvious call. The Snowflake stage comes next.

`Python` `dbt Core` `Dagster` `DuckDB` `AWS` `Terraform` `GitHub Actions` `Parquet` `pytest` `sqlfluff`

### [Vital Signals: Medicare Part D Spending Review](https://vitalsignals.shinyapps.io/vital-signals-cp7/) · MS capstone (team of three)

A decision-support tool that helps a Medicare Part D plan analyst choose which prescriber-drug pairs to review first, up to the number their team can handle. Built with Hope Mutema and Weston Nyabeze on public CMS data for Washington, DC internal medicine prescribers; I was project manager and quality lead.

- **Approach:** 2023 data predicts which of 10,278 pairs land in the top 10% of 2024 cost. Logistic regression and random forest were tested against a simple sort by 2023 cost, with prescriber-level bootstrap intervals and a fairness audit of records where CMS hides small patient counts.
- **Outcome:** the model did not clearly beat the simple sort, so the tool ranks by the sort and shows the model only for comparison. It masks prescriber IDs, lets the analyst set the list length, shows newly high-cost pairs separately, and lists the 19.8% of 2024 spending it cannot score.
- **My technical work:** an R pipeline that rolls brand-level CMS rows up to prescriber-drug pairs with total-preservation checks; the coverage analysis against the national CMS file; the fairness audit that led us to drop a missing-data flag; paired bootstrap and equal-workload evaluation; and a Python script that recomputes every report figure from source.

`R` `Shiny` `caret` `randomForest` `Quarto` `Python`

### [AI Use Case Intake & Risk Check](https://github.com/LibertyKanojerera/ai-usecase-intake)

An intake and risk review tool for AI use cases. A config-driven rubric maps to the NIST AI RMF and screens for EU AI Act exposure.

- **Guardrails:** Deterministic rules set a minimum risk tier that the model can raise but never lower. Personal data is masked with Microsoft Presidio before any model call. The audit log is insert-only.
- **Evaluation:** tested on 11 synthetic requests whose expected tiers were set before any code was written. Rules alone matched 10 of 11, and a prompt-injection attempt could not move the rules floor. The project has 171 automated tests.

`Python` `Streamlit` `Claude API` `Presidio` `SQLite`

### [RatGuard DC](https://github.com/LibertyKanojerera/RatGuard-DC) · [live app](https://ratguard.streamlit.app/)

A forecasting and decision tool that predicts next-quarter rat complaints across about 570 DC census block groups, built from DC 311 requests, ArcGIS open data and weather.

- **Validation:** XGBoost Poisson models validated out of time with a purge gap and bootstrap confidence intervals. The top 10% of flagged areas captured 36.9% of next-quarter requests.
- **Explainability and equity:** SHAP drivers become plain-language fix plans, and an equity audit looks for under-reporting.
- **Honest reporting:** the project documents what the model *doesn't* add over a naive baseline.

`Python` `XGBoost` `SHAP` `GeoPandas` `Streamlit`

### More

- **[PneumaQuery](https://github.com/LibertyKanojerera/PneumaQuery):** an AI digital twin for monitoring post-transplant patients. A Random Forest risk classifier had zero high-risk patients misclassified as low-risk, and Salesforce alerts were sent over OAuth2.
- **PAH platform on Azure Databricks** (the original build): a Bronze/Silver/Gold medallion platform with Unity Catalog, survival modeling of therapy persistence (Kaplan-Meier, Cox), and a Power BI semantic model.
- **Mortgage denial prediction (HMDA 2024):** a team project comparing classifiers on 90,957 Virginia applications, with fair-lending checks for outcome leakage and race proxies.

---

## Toolkit

**Data engineering:** Python · SQL · dbt Core · Dagster · DuckDB · Azure Databricks (Spark, Delta Lake, Unity Catalog) · AWS (S3, IAM, Secrets Manager) · Terraform · Parquet · PostgreSQL · SQL Server · Docker · GitHub Actions · Azure DevOps

**Analytics and ML:** pandas · scikit-learn · XGBoost · SHAP · lifelines · R (tidyverse, caret, glmnet) · forecasting · survival analysis · Power BI (DAX) · Tableau · Streamlit

**Applied AI and governance:** RAG · Claude API with structured outputs · Microsoft Foundry · NIST AI RMF · EU AI Act screening · ML fairness auditing

**Health data and enterprise systems:** HL7/FHIR · GS1 master data · eLMIS · Dynamics 365 Business Central · DHIS2 · GxP validation (IQ/OQ/PQ)

**Certifications:** Azure AI Fundamentals · ITIL 4 Foundation

---

## Recognition

- **Grand Prize**, inaugural USAID Science & Technology Pioneers Prize (2014), for Delivery Team Topping Up; I developed and owned the program's Top Up logistics software
- **3rd Place**, Stevan Holmberg AI & Healthcare Innovation Competition, American University (2026)
- **3rd Place (team)**, Veloric Center AI-Driven Sustainable Communities Impact Challenge (2025)
