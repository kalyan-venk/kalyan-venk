<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/name-dark.svg">
  <img src="assets/name-light.svg" alt="Kalyan Venkatesh - Data Engineering and Analytics" width="360" height="78">
</picture>

<p align="center">
  <a href="https://linkedin.com/in/kalyan-venk" title="LinkedIn"><img src="https://raw.githubusercontent.com/kalyan-venk/kalyan-venk/9e96206423db587a435d549fe871a185e34a0e20/assets/linkedin.svg" alt="LinkedIn" width="24" height="24"></a>&nbsp;&nbsp;&nbsp;
  <a href="mailto:adavivenkatesh@gmail.com" title="Email"><img src="https://raw.githubusercontent.com/kalyan-venk/kalyan-venk/9e96206423db587a435d549fe871a185e34a0e20/assets/email.svg" alt="Email" width="24" height="24"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://kalyanvenk.com/" title="Portfolio"><img src="https://raw.githubusercontent.com/kalyan-venk/kalyan-venk/9e96206423db587a435d549fe871a185e34a0e20/assets/portfolio.svg" alt="Portfolio" width="24" height="24"></a>
</p>

</div>

Hey! I'm Kalyan. I spent 2 years at sensen.ai working with SQL, Python and production data. Much of my work started with a problem reported by an on-site stakeholder. I investigated the data, built the solution and stayed involved through deployment and verification.

I maintained shared SQL logic across 80+ client deployments and built automated reporting pipelines. I also developed a model evaluation framework that became the company standard across 26 parking deployments.

I'm now building Product Compass, a project that turns publicly reported software issues into reliable datasets for operational analysis.

<br>

## SKILLS

| Category | Skills |
|---|---|
| **Languages & Databases** | Python, SQL, PostgreSQL |
| **Data Engineering & Analytics** | Data Modeling, ETL, Data Pipelines, dbt, Snowflake, Pandas, NumPy |
| **Data Quality & Evaluation** | Data Validation, Reconciliation, Automated Reporting, Model Evaluation, Benchmarking |
| **Development & Delivery** | Git, Linux, AWS, FastAPI, Software Testing |

<br>

## WORK EXPERIENCE

**sensen.ai | Software Engineer** · Jan 2023 - Aug 2024

- Maintained shared SQL logic across 80+ client deployments, using reusable materialized views and PostgreSQL functions to turn production records into reporting datasets. Processed about 30,000 weekly vehicle observations into parking sessions, productivity reports and aggregated metrics.
- Built and deployed 300+ automated reporting pipelines across 4 countries, extracting production data with client-specific filters and generating PDF, HTML, Excel and CSV outputs. Worked with on-site stakeholders to understand requirements, validate results and verify each solution after deployment on client servers.
- Automated an invoicing workflow that reduced manual work from more than 10 hours to about 2 hours per week.
- Developed a production model evaluation framework adopted across 26 parking deployments. Connected missing vehicle entry or exit records to unbillable sessions, helping reduce unbillable parking events by approximately 5% and protect about $6,000 monthly per site.

**sensen.ai | Software Engineer Intern** · Aug 2022 - Jan 2023

- Built 8 ticket-generation APIs backed by PostgreSQL functions and automated an image-retention workflow in Python. The initial cleanup reclaimed 400+ GB while preserving readable evidence images and deferred server upgrades by 4–5 months.

<br>

## PROJECTS

### Product Compass

An ongoing project for investigating publicly reported AI-product problems. Its scope includes API ingestion, SQL and dbt transformations, Snowflake, dashboard reporting and spreadsheet comparisons of operational options.

- Collects GitHub issues through a Python workflow with date filtering, pagination and request pacing. The first dataset contains 1,159 unique Codex reports from a 7-day period.
- Loads issue records into PostgreSQL with repeatable inserts and updates, preserving source links, timestamps and labels while refreshing existing records without duplicates.
- Reconciles all 14 mapped fields against the saved source data and summarizes reports by date, state and label to support investigation of product problems.

### [Graduate Research: Runtime Hallucination Monitoring in Multi-Agent LLM Systems](https://kalyanvenk.com/inference-reliability)

*Under review*

- Architected a LangGraph Planner-Critic-Fixer pipeline with AST checks, selective reversion & MLflow tracking across 5 local 3B-8B model families, 10 experimental phases & 3 code benchmarks.
- Measured a +1.37-point average pass@1 gain across 9 conditions on a 3B planner but found naive monitoring reduced Qwen2.5 Coder 7B from 90% to 86% (p=0.020), showing it can harm stronger models.

<br>

## EDUCATION

<table>
  <tr>
    <td><strong>MS Computer Science</strong></td>
    <td>DePaul University · Chicago, IL · Sep 2024 - Jun 2026 · GPA 3.88</td>
  </tr>
  <tr>
    <td><strong>BTech Engineering</strong></td>
    <td>Visvesvaraya National Institute of Technology, Nagpur · Jul 2017 - May 2021 · GPA 7.85</td>
  </tr>
</table>

<br>

## CERTIFICATIONS

- **[AWS Certified Cloud Practitioner](https://www.credly.com/badges/3cb43cfd-9b9c-42e1-a13b-26fa16bf0cbe/public_url)**
