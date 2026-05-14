# Data Engineering Best Practices

> A checklist of standards every pipeline should meet.

Use this checklist during design reviews, code reviews, and production readiness assessments. Tailor items to your organisation's platform and compliance requirements.

---

## Security

- [ ] Secrets and credentials are stored in a secrets manager (e.g., Databricks Secrets, Azure Key Vault) — never in plain text or notebooks
- [ ] Service principals are used for pipeline execution — not personal user accounts
- [ ] Least-privilege access is applied to all data assets, compute, and storage
- [ ] Data is encrypted at rest and in transit
- [ ] Sensitive columns (PII, financial data) are masked or redacted using column-level security

---

## Data Quality

- [ ] Data quality expectations / constraints are defined and enforced at ingestion and transformation layers
- [ ] Null checks, range checks, and referential integrity checks are applied to critical fields
- [ ] Invalid records are quarantined or logged rather than silently dropped
- [ ] Row counts and key metrics are validated between pipeline stages
- [ ] Duplicate detection and deduplication logic is implemented for all ingestion pipelines

---

## Performance

- [ ] Tables use appropriate partitioning or liquid clustering strategies for query patterns
- [ ] Small file compaction (`OPTIMIZE`) and vacuuming are scheduled for Delta tables
- [ ] Compute cluster sizes are right-sized for workload — autoscaling is enabled where appropriate
- [ ] Serverless compute is used for ETL and SQL workloads where available
- [ ] Broadcast joins are used for small lookup tables to avoid shuffle overhead
- [ ] Caching is applied deliberately — not left on by default for large datasets

---

## Governance

- [ ] All data assets are registered in Unity Catalog with appropriate owner, tags, and descriptions
- [ ] Data classification labels (e.g., PII, Confidential) are applied to tables and columns
- [ ] Data contracts or schemas are defined and versioned for producer-consumer agreements
- [ ] Retention and deletion policies are documented and enforced (e.g., GDPR right-to-erasure)
- [ ] Row-level and column-level security policies are applied where required

---

## Pipeline Design

- [ ] Pipelines are parameterized for environment promotion (dev / staging / prod) — no hardcoded paths or catalog names
- [ ] Pipelines are idempotent — re-running produces the same result without duplicating or corrupting data
- [ ] Logic is modular and broken into reusable components (Bronze → Silver → Gold layers)
- [ ] Pipelines use incremental / watermark-based processing rather than full reloads wherever possible
- [ ] Source schema changes are handled gracefully via schema evolution or enforcement policies
- [ ] Change Data Capture (CDC) is used for database sources instead of full table scans

---

## Observability

- [ ] Pipelines emit structured logs with consistent metadata (pipeline name, run ID, row counts, duration)
- [ ] Alerts are configured for pipeline failures, SLA breaches, and data quality violations
- [ ] Data lineage is tracked and queryable (e.g., via Unity Catalog system tables)
- [ ] Pipeline run history and metrics are retained and accessible for debugging
- [ ] Dashboards or monitors exist to track pipeline health across environments

---

## Reliability & Recovery

- [ ] Retry logic with exponential backoff is configured for transient failures
- [ ] Streaming pipelines use checkpointing to guarantee exactly-once or at-least-once processing
- [ ] Failed pipeline runs can be safely restarted from the point of failure without manual intervention
- [ ] Critical pipelines have defined recovery runbooks and on-call escalation paths
- [ ] Disaster recovery and backup strategies are defined for critical Delta tables

---

## CI/CD & DevOps

- [ ] Pipeline code is version-controlled in Git — no ad-hoc edits in production notebooks
- [ ] Databricks Asset Bundles (or equivalent) are used to manage deployment across environments
- [ ] Unit and integration tests exist for transformation logic and are run in CI on every PR
- [ ] Pipeline configurations (compute, schedules, parameters) are defined as code — not manually via UI
- [ ] Deployment to production requires a peer code review and passing CI checks
- [ ] Secrets and environment-specific values are injected at deploy time — not stored in code
