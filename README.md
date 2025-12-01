Project Overview

Nemor is a compliance automation platform combining ML/NLP, a deterministic rules engine, and an auditable data pipeline to detect potential regulatory, financial, or policy violations. It prioritizes explainability, data privacy, and extensibility for additional jurisdictions and rulesets.

Key Capabilities

Real-time and batch data ingestion (transactions, documents, logs)

ML/NLP models for risk scoring and classification

Rules engine for deterministic checks and workflows

Case management and human-in-the-loop review UI

Immutable audit logs and exportable compliance reports

Integrations with external systems (banks, KYC providers, messaging, storage)

Quickstart (Day 1)

Clone the repo: git clone <repo-url>

Create a Python virtual environment: python -m venv .venv then source .venv/bin/activate (Unix) or .venv\Scripts\activate (Windows).

Install dev dependencies: pip install -r requirements-dev.txt.

Run linters and tests: make lint && make test (or pytest).

Contribution

Follow the branching model: main for stable, develop for integration, feature branches feature/<name>.

Run pre-commit hooks before pushing.

Open PRs against develop; include unit tests and docs for new features.

License & Code of Conduct

Add license (e.g., MIT/Apache-2.0) and a CODE_OF_CONDUCT.md in /docs.

High-level Architecture

Components:

Ingestion Layer — Receives data from APIs, message queues, file uploads, and connectors; performs validation, normalization, initial enrichment.

Storage Layer — Separates raw/landing storage, processed data store, and model/artifact store. Use object storage for raw artifacts + relational DB for metadata and case records.

ML / NLP Engine — Model training and inference pipelines. Responsible for feature extraction, risk scoring, and explanation metadata.

Rules Engine — Deterministic checks, jurisdictional rule sets, and configurable workflows. Emits hits, severity, and suggested remediation.

Orchestration / Worker Layer — Handles async jobs (Celery / RQ / Airflow) and schedules retraining/tasks.

API / Backend — REST/gRPC service exposing inference, case management, configuration, and admin endpoints.

UI — Dashboards for alerts, case review, rule editor, model explainability view, and export tools.

Audit / Logging — Immutable event log (append‑only), access logs, and change tracking for rules/models.

Security & IAM — Authentication (OAuth2 / SSO), RBAC, encryption at rest/in transit, secret management.

Data flow (simplified):

External source → Ingestion → Raw storage.

Normalizer → Feature store / processed DB.

ML/NLP + Rules engine → Scores & findings → Case Manager → Human review.

Audit logs & reports produced; feedback stored for retraining.

Non-functional focuses: explainability, auditability, high availability, and data minimization/privacy.