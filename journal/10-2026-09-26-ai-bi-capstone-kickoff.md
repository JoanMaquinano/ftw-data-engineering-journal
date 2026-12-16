# Journal - 2026-09-26 - AI/BI Capstone Kickoff

## Today in one sentence
- Today I learned how reporting, dashboard design, data storytelling, governance, and pipeline engineering come together for a capstone that turns engineered data into a defensible AI/BI story.

## What I learned
- **Reporting refactoring:** Refactoring improves how the implementation works while preserving the same inputs and outputs.
- **dbt and SQL transformations:** dbt belongs in the transformation and data-quality area of a pipeline, closer to the edge of the analytics path than to ingestion-only work.
- **DuckDB optimization:** DuckDB can support compute and cost optimization, and failure notifications can route differently in development and production.
  - Development failures can notify the developer.
  - Production failures can notify the full five-person team.
- **Pipeline experimentation:** Breaking a pipeline intentionally helps verify recovery behavior and identify weak assumptions.
- **DLT ingestion:** Data Load Tool (DLT) can pull API data into a warehouse and reduce hardcoding in ingestion scripts.
  - Open-Meteo API data can be downloaded through scripts or ingested through DLT into a `weather_bronze` table.
  - API tokens can create setup difficulties; when the problem is not code, configuration and access need separate investigation.
  - DLT introduces a separate environment, so the ingestion pattern must support both a SQL warehouse and Spark.
- **Local-to-production path:** Development can begin locally and then move to Databricks for production-style execution.
- **Career positioning:** Learning above baseline matters, and future-proofing a pipeline means building for change rather than only the current task.
- **Reporting roles:** Different roles sit at different distances from production, developers, business stakeholders, or engineering decisions, and each requires a combination of domain knowledge, collaboration, funding awareness, or technical depth.
- **Potential engineering goals:** Data product engineer, ML data engineer, and feature engineer all build on strong data engineering fundamentals.
- **Dashboard purpose:**
  - Strategic dashboards serve top management with quick summaries such as YTD and QTD metrics.
  - Operational dashboards help middle management monitor recent operations, such as the last seven days of sales.
  - Analytical dashboards let business analysts filter and explore granular data interactively.
- **Dashboard design:**
  - Evaluate with the eye and compare metrics against goals using clear, restrained signals.
  - Use color, form, and position intentionally to lead attention.
  - Prefer consistency and meaningful emphasis over heavy use of color.
  - Avoid excessive red, yellow, and green because they can exclude color-blind users; blue and orange are useful alternatives.
  - Limit blank space, keep views organized, and aim for no more than six views on one dashboard.
  - Avoid 3D charts.
  - The top left is the strongest starting position and the bottom right is usually the weakest emphasis zone.
- **Choosing visualizations:** Pie charts are poor for ordinal data, negative values, or pattern comparison. A treemap works for many categorical values, while a bar chart is often better for precise comparison.
- **Chart layout:** Place the most important fields on the X or Y axis and less important fields in color, size, or shape.
- **Reference lines:** Bar charts can use reference lines to show targets or thresholds; a bullet chart is one useful form.
- **Data storytelling:** Combine data, visuals, and narrative to move an audience through awareness, consideration, conversion, loyalty, and advocacy.
- **Story structure:** Start with a problem statement, then establish general demographics, local demographics, and an issue deep dive before ending with a clear call to action.
- **Audience questions:** Ask who the audience is, what questions they have, what answers can be found, what follow-up questions remain, and what conversations should result.
- **MECE categories:** Mutually exclusive categories do not overlap, and collectively exhaustive categories cover all possible cases.
- **Design principles:** Define the purpose, know the audience, be truthful, and collect feedback; a polished dashboard is not enough if it misleads or lacks context.
- **AI/BI dashboards:** AI/BI dashboards support filters, parameters, and reporting tiles, while notebook dashboards are more suitable for querying and exploration.
- **Personal AI governance:** Do not send professional data to AI tools until data, environment, output, and accountability gates all pass.
- **AI governance gates:**
  - Data: confirm permission and remove PII, transaction details, confidential information, credentials, schemas, or sensitive composite identifiers where possible.
  - AI: verify that the selected tool and environment are appropriate.
  - Output: validate generated results and consider backfill, forward fill, and implied assumptions.
  - Accountability: be able to explain and defend the final result.
- **Capstone definition:** The end result should move from ingestion through engineered data, Gold marts, dashboards and AI/BI, and a defensible presentation.

## Terms I am still learning
- **Refactoring** - Changing implementation details without changing the same input-to-output behavior.
- **dbt** - A framework for SQL-based transformations and data-quality checks.
- **DuckDB** - An in-process analytical database used to optimize analytical computation locally.
- **DLT** - A data loading framework that supports repeatable ingestion from sources such as APIs.
- **MECE** - A categorization rule that each item belongs to one category and all categories cover the full set.
- **Gold mart** - A curated, analytics-ready data product organized for a reporting or business-use case.

## What confused me
- How to balance a polished dashboard with a truthful, concise story.
- How to distinguish ingestion problems from environment, token, or access problems.
- How much technical detail belongs in the capstone presentation versus the engineering appendix.

## One small next step
- [ ] Define the capstone problem, audience, data sources, Gold marts, dashboard questions, and presentation story.

## Git checkpoint
- [ ] I created or updated a file
- [ ] I wrote a commit
- [ ] I pushed my changes

## Decisions or assumptions (optional)
- Start locally, then implement and validate the production pattern in Databricks.
- Treat API ingestion with DLT as a separate pattern that must work for both SQL warehouse and Spark environments.
- Use data minimization and anonymization before exposing any quasi-identifying or sensitive data to AI tools.

## Evidence from today (optional)
- Open-Meteo API ingestion flow: API → download scripts or DLT → `weather_bronze`.
- Capstone flow: floating datasets → ingestion → Gold marts → AI/BI dashboards → 15-20 minute presentation.

## Reflection (optional)
- What felt easy today?
- Recognizing the relationship between dashboard structure, purpose, and the audience.
- What felt difficult today?
- Combining technical pipeline decisions with visual storytelling and governance in one coherent capstone narrative.
- What do I want to understand better next time?
- How to choose the smallest set of Gold marts and dashboard views that answer the most important business questions.

## Mood or meme (optional)
- From engineered data to a live AI/BI story: build it carefully, explain it clearly, and defend it confidently.
