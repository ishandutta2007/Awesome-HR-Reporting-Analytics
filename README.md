<p align="center">
  <img src="assets/banner.svg" alt="Awesome HR Reporting & Analytics Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome-HR-Reporting-Analytics

## 🌐 Top HR Reporting & Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on People Analytics, Headcount & Attrition Forecasting, Dynamic Org Charts, Compensation & DEIB Dashboards, HRIS ELT Pipelines & Employee Pulse Surveys*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **HR Reporting & Analytics**. These platforms transform raw HRIS, ATS, payroll, performance, and engagement data into actionable workforce intelligence—tracking headcount growth, voluntary/involuntary attrition rates, flight-risk predictions, compensation benchmarks, span-of-control org charts, recruitment funnel velocity, and employee engagement surveys.

**Examples** include Paylocity Reporting and Analytics, Visier, ChartHop, One Model, Crunchr, Orgnostic, Culture Amp, Microsoft Power BI, Tableau, and Google Cloud Looker (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted BI & people-analytics dashboards (`Apache Superset`, `Metabase`, `Lightdash`, `Frappe Insights`, `Evidence`, `Redash`, `Streamlit`), HRIS/HCM analytics & dynamic org-chart tools (`Frappe HR`, `Horilla HR`, `MintHCM`, `Balkan / d3-org-chart`), employee engagement & pulse survey platforms (`Formbricks`, `LimeSurvey`), and HRIS data-warehouse & attrition ML pipelines (`Airbyte`, `dlt`, `Cube`, `lifelines`) — ideal for people-analytics leads, HRIS analysts, data scientists, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📈 Sector Overview & Market Dynamics

The global HR & People Analytics market is valued at approximately **$5.3 billion to $7.8 billion in 2026** (growing at ~12.5%–14% CAGR), driven by enterprise shifts from descriptive reporting to predictive attrition, pay-equity compliance, and AI-assisted workforce planning. The sector is **moderately fragmented**: a long tail of specialized point solutions (org charting, DEIB, pulse surveys, talent intelligence) competes alongside a concentrated top tier of major HCM suites and enterprise BI platforms (such as SAP, Workday, Microsoft, Salesforce/Tableau, and Visier) rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Looker](https://google.com)** | Semantic-layer BI platform enabling organizations to govern standardized HR metrics (e.g., annualized turnover, time-to-hire, compa-ratio) via LookML across data warehouses. | ~$5,000/month ($60,000/year, Standard Edition; ~$30/mo Viewer, ~$60/mo Standard, ~$125/mo Developer) | 14-day free trial for Looker (Google Cloud core) instances via Google Cloud Console | ~$3.5T–$3.6T market cap (Alphabet Inc.) |
| **[Microsoft Power BI](https://microsoft.com)** | Enterprise business intelligence suite widely used by HR teams to build interactive DAX-powered headcount, payroll variance, and recruitment funnel reports. | $14/user/month (Power BI Pro, billed annually) | Free tier ($0): Power BI Desktop & personal "My Workspace" only, 1 GB model size limit, 8 scheduled refreshes/day, no sharing/collaboration | ~$3.4T–$3.5T market cap ($245B+ annual revenue, Microsoft) |
| **[Tableau (Salesforce)](https://tableau.com)** | Visual analytics platform empowering people-analytics analysts to explore multi-source HRIS, survey, and compensation datasets with interactive executive dashboards. | $15/user/month (Viewer, Standard Edition, billed annually; Explorer $42, Creator $75) | Free hosted trial for Tableau Cloud; Tableau Public is free forever (all published data is public) | ~$122B–$125B market cap ($35B+ annual revenue, Salesforce) |
| **[Paylocity Reporting and Analytics (Modern Workforce Index)](https://paylocity.com)** | HCM-native workforce analytics and reporting suite offering predictive retention insights, compensation dashboards, labor cost breakdowns, and automated compliance reports. | ~$5–$10+ PEPM (estimated base HR & payroll package; custom quote + onboarding fee) | No self-service free tier or free trial; live sales-led demo only | ~$9.1B market cap ($1.77B FY26 revenue) |
| **[Culture Amp](https://cultureamp.com)** | Employee experience and engagement analytics platform combining scientifically validated pulse surveys, 360-degree performance reviews, and benchmarked retention analytics. | ~$4,500–$10,000/year minimum floor (annual contract, quote-based by headcount) | No self-service free tier or free trial; sales-led demo only | ~$1.5B valuation (~$177M–$230M est. ARR) |
| **[Orgnostic (Culture Amp)](https://cultureamp.com)** | People analytics platform connecting HRIS, ATS, and survey systems into automated executive dashboards tracking hiring velocity, onboarding health, and turnover drivers. | ~$4 PEPM (historical Pro tier) | 14-day unrestricted Pro free trial (no credit card); downgrades to Free Plan (1 HRIS + 1 ATS, limited history) | Acquired by Culture Amp ($1.5B parent valuation; ~$6.5M–$7.3M pre-acquisition funding) |
| **[Visier](https://visier.com)** | Enterprise people analytics platform delivering pre-built workforce data models, AI-driven attrition prediction, compensation equity analysis, and organizational planning. | Custom enterprise quote (targets 1,000+ employees; no flat self-serve tier) | No public free tier or self-service trial; 30-day targeted enterprise sandbox/evaluation via sales | $1B+ valuation (~$100M–$150M+ est. ARR) |
| **[ChartHop](https://charthop.com)** | Dynamic org-chart, headcount planning, and people analytics platform uniting live HRIS/ATS visualizations, compensation review cycles, and scenario modeling. | ~$2/user/month (historical Basic) to $5–$8 PEPM (~$9,000/year minimum contract) | 14-day free trial (Basic tier: org charts, maps, dashboards, select integrations); full modules via demo | ~$160M–$275M est. valuation (~$25M–$30M est. ARR) |
| **[One Model](https://onemodel.co)** | Enterprise people data orchestration and analytics platform automating HRIS data ingestion, governed metric definitions, and transparent machine-learning workforce forecasts. | Custom enterprise quote (Essentials, Data Mesh, Enterprise editions) | No free tier or free trial; structured demo/walkthrough via sales | ~$83.8M total venture funding (private growth-stage SaaS) |
| **[Crunchr](https://crunchr.com)** | Self-service people analytics and strategic workforce planning solution offering intuitive dashboards for retention, diversity/DEIB, skills intelligence, and org design. | ~$3.80–$6.99/user/month (third-party est.; custom enterprise quote) | No free tier or self-service free trial; guided demos and proofs-of-concept via sales | ~$4.8M–$7.5M est. ARR (Series A private SaaS) |

## 🛠️ Open-Source GitHub Projects

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Real-time operational workforce dashboards tracking helpdesk SLAs, recruiting velocity, and attendance trends.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Apache-2.0 enterprise data exploration and BI platform featuring 40+ interactive visualizations, Row-Level Security (RLS) for department managers, SQL Lab, and executive HR dashboards.

- **[Scikit-Learn (`scikit-learn/scikit-learn`)](https://github.com/scikit-learn/scikit-learn)** [![GitHub_Stars](https://img.shields.io/github/stars/scikit-learn/scikit-learn?style=social&color=white)](https://github.com/scikit-learn/scikit-learn/stargazers)  
  BSD-3-Clause machine learning library used to build transparent, bias-audited employee turnover and compensation equity models.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  AGPL-3.0 self-service BI and analytics platform enabling HR leaders to build drill-through headcount, attrition, and recruiting funnel dashboards without writing SQL.

- **[Streamlit (`streamlit/streamlit`)](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Apache-2.0 Python framework for rapidly building interactive people-analytics web apps, attrition simulators, and compensation calculators.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed in-process SQL OLAP engine for running fast local analytics over exported HRIS Parquet/CSV snapshots without spinning up heavy warehouse infrastructure.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub_Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  BSD-2-Clause SQL-first query and visualization platform for building scheduled HRIS reports, headcount alerts, and recruiting funnel dashboards.

- **[SHAP (`shap/shap`)](https://github.com/shap/shap)** [![GitHub_Stars](https://img.shields.io/github/stars/shap/shap?style=social&color=white)](https://github.com/shap/shap/stargazers)  
  MIT-licensed explainable AI library used to interpret feature importance in employee flight-risk and compensation equity models.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  ELv2 / MIT open-source ELT platform syncing incremental data from BambooHR, Workday, Greenhouse, Lever, Gusto, and ADP into PostgreSQL, Snowflake, or DuckDB for unified HR reporting.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Apache-2.0 open-source semantic layer and headless BI API centralizing governed people-analytics definitions, role-based access rules, and pre-aggregation caching.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  AGPL-3.0 open-source GenBI semantic Text-to-SQL engine enabling HR executives to ask natural-language workforce questions safely over governed HR data warehouses.

- **[dbt-core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Apache-2.0 transformation framework for turning raw HRIS, ATS, and payroll tables into clean, tested dimensional people-analytics data marts (`dim_employees`, `fact_attrition`).

- **[Formbricks (`formbricks/formbricks`)](https://github.com/formbricks/formbricks)** [![GitHub_Stars](https://img.shields.io/github/stars/formbricks/formbricks?style=social&color=white)](https://github.com/formbricks/formbricks/stargazers)  
  AGPL-3.0 modern open-source experience and survey platform enabling people-ops teams to run anonymous employee engagement, onboarding, and exit pulse surveys with automated analytics.

- **[Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  MIT-licensed PII anonymization and pseudonymization toolkit for protecting employee names, IDs, and emails before feeding HR datasets into BI tools or ML models.

- **[Frappe HR (`frappe/hrms`)](https://github.com/frappe/hrms)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  GPL-3.0 100% open-source HR suite offering interactive org charts, recruitment analytics, attendance heatmaps, and payroll cost reports.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  MIT-licensed BI-as-code framework turning SQL queries and Markdown into reproducible monthly board-level People & Compensation reports powered by DuckDB WASM.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  MIT-licensed open-source Looker alternative built natively on dbt allowing people-analytics engineers to define governed HR metrics in YAML and expose self-service dashboards.

- **[dlt - data load tool (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Apache-2.0 lightweight Python ELT library enabling people-analytics teams to ingest HRIS, ATS, and survey APIs with automatic schema evolution and state tracking.

- **[LimeSurvey (`LimeSurvey/LimeSurvey`)](https://github.com/LimeSurvey/LimeSurvey)** [![GitHub_Stars](https://img.shields.io/github/stars/LimeSurvey/LimeSurvey?style=social&color=white)](https://github.com/LimeSurvey/LimeSurvey/stargazers)  
  GPL-2.0 enterprise-proven open-source survey and statistical analysis platform used for large-scale 360-degree feedback, eNPS, and organizational climate assessments.

- **[lifelines (`CamDavidsonPilon/lifelines`)](https://github.com/CamDavidsonPilon/lifelines)** [![GitHub_Stars](https://img.shields.io/github/stars/CamDavidsonPilon/lifelines?style=social&color=white)](https://github.com/CamDavidsonPilon/lifelines/stargazers)  
  MIT-licensed Python survival analysis library widely used by people-analytics data scientists to model employee tenure, Kaplan-Meier retention curves, and Cox proportional-hazards attrition risk.

- **[Fairlearn (`fairlearn/fairlearn`)](https://github.com/fairlearn/fairlearn)** [![GitHub_Stars](https://img.shields.io/github/stars/fairlearn/fairlearn?style=social&color=white)](https://github.com/fairlearn/fairlearn/stargazers)  
  MIT-licensed Python toolkit assessing and mitigating demographic fairness/bias in compensation equity and promotion analytics.

- **[Horilla HR (`horilla-opensource/horilla`)](https://github.com/horilla-opensource/horilla)** [![GitHub_Stars](https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white)](https://github.com/horilla-opensource/horilla/stargazers)  
  LGPL-2.1 self-hosted Django HRMS featuring built-in HR analytics dashboards tracking recruitment pipelines, employee turnover, leave trends, attendance, and performance OKRs.

- **[d3-org-chart (`bumbeishvili/org-chart`)](https://github.com/bumbeishvili/org-chart)** [![GitHub_Stars](https://img.shields.io/github/stars/bumbeishvili/org-chart?style=social&color=white)](https://github.com/bumbeishvili/org-chart/stargazers)  
  MIT-licensed highly customizable D3.js organizational chart library powering interactive, zoomable, searchable hierarchy and span-of-control visualizations (ChartHop-style UIs).

- **[OrangeHRM Open Source (`orangehrm/orangehrm`)](https://github.com/orangehrm/orangehrm)** [![GitHub_Stars](https://img.shields.io/github/stars/orangehrm/orangehrm?style=social&color=white)](https://github.com/orangehrm/orangehrm/stargazers)  
  GPL-3.0 established HRIS platform providing customizable PIM employee demographic reports, leave balance summaries, attendance logs, and audit trails.

- **[Frappe Insights (`frappe/insights`)](https://github.com/frappe/insights)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/insights?style=social&color=white)](https://github.com/frappe/insights/stargazers)  
  AGPL-3.0 open-source BI tool pairing seamlessly with Frappe HR for self-hosted people-analytics dashboards and SQL reporting.

- **[MintHCM (`minthcm/minthcm`)](https://github.com/minthcm/minthcm)** [![GitHub_Stars](https://img.shields.io/github/stars/minthcm/minthcm?style=social&color=white)](https://github.com/minthcm/minthcm/stargazers)  
  GPL-3.0 open-source Human Capital Management system featuring competency/skills gap reporting, recruitment metrics, time utilization, and HR analytical reports.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-HR-Reporting-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-HR-Reporting-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-HR-Reporting-Analytics**! 🙏  
If you found this curation helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your network.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
