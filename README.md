# Digital-Lending-Transformation
Digital Loan Origination Transformation
# Northstar Bank Group — Digital Lending Transformation

**Business Analysis | Digital Transformation | Banking Operations | Data Analytics | Solution Design | Agile Delivery**

## Project Overview

The Northstar Bank Group Digital Personal Loan Origination Transformation (NBG-DLOT) is a comprehensive, fictional banking transformation case study focused on improving the digital personal loan application and origination lifecycle.

The project demonstrates how a Lead Business Analyst approaches the analysis, design, documentation, data requirements, integration, delivery, testing and implementation readiness of an enterprise digital lending solution.

The proposed transformation covers the customer application journey, identity verification, consent management, document collection, case management, assessment workflows, credit decision-service integration, referrals, notifications, disbursement integration, audit controls and operational reporting.

**Project classification:** Self-directed professional portfolio simulation
**Organisation:** Northstar Bank Group (fictional)
**Geographical context:** Modelled on Ireland and United Kingdom business scenarios
**Business domain:** Banking and Financial Services
**Project role:** Lead Business Analyst (simulated)
**Delivery approach:** Hybrid Agile
**Database:** MySQL 8
**Analytics:** Microsoft Power BI
**Process modelling:** BPMN
**Integration approach:** REST API and asynchronous service interactions

## Business Problem

The fictional bank requires a more controlled and digitally enabled personal loan origination process.

The proposed transformation addresses business challenges associated with:

- Incomplete customer applications.
- Repeated manual data entry.
- Disconnected verification and document processes.
- Limited visibility into application progress.
- Manual case assignment and exception handling.
- Delays in decision-service interactions.
- Inconsistent customer status communication.
- Limited operational reporting and performance visibility.
- Inadequate traceability across material application events.

These are scenario assumptions created for the portfolio exercise. They are not claims about an actual financial institution.

## Project Objectives

The proposed solution aims to:

1. Improve application completeness and validation.
2. Provide a controlled digital application journey.
3. Integrate identity verification and document services.
4. Improve case management and operational workflow.
5. Integrate with an existing, separately governed credit decision service.
6. Support controlled referrals and exception management.
7. Improve customer status notifications.
8. Strengthen auditability and access control.
9. Improve operational reporting and management information.
10. Establish controlled migration, UAT and implementation readiness.

## Proposed Success Measures

| Measure | Assumed baseline | Proposed target | How measured |
|---|---:|---:|---|
| First-time-right application completeness | 62% | 88% | Applications passing intake validation without rework ÷ total submitted |
| Median initial review time | 4 business days | 1.5 business days | Submission timestamp to first reviewer decision, from workflow logs |
| Eligible status changes communicated within one business day | 70% | 95% | Notifications sent within 1 business day ÷ eligible status changes |
| Material decisions and overrides with required audit evidence | 80% | 100% | Sampled decisions with complete audit trail ÷ sample size |
| Reduction in duplicated manual field entry | Baseline field count | 50% reduction | Fields re-keyed per application, before and after, from the process map |

These are proposed scenario targets. Baselines, definitions and targets require business validation and approval. They are not achieved results.

## Project Artefacts

The repository contains the following project workstreams:

| ID               | Workstream               | Key deliverables                                                               |
| ---------------- | ------------------------ | ------------------------------------------------------------------------------ |
| NBG-DLOT-001     | Project initiation       | Project charter and business case                                              |
| NBG-DLOT-002–004 | Governance and discovery | Governance, stakeholder analysis and elicitation                               |
| NBG-DLOT-005     | Business requirements    | Business Requirements Document                                                 |
| NBG-DLOT-006     | Functional requirements  | Functional Requirements Document                                               |
| NBG-DLOT-007     | Process modelling        | BPMN, AS-IS/TO-BE and gap analysis                                             |
| NBG-DLOT-008     | Data engineering         | Data models, data dictionary, MySQL database and SQL analysis                  |
| NBG-DLOT-009     | Solution architecture    | Architecture, APIs, integrations and architecture decisions                    |
| NBG-DLOT-010     | Agile delivery           | Epics, user stories, backlog, sprint and release planning                      |
| NBG-DLOT-011     | Business intelligence    | Power BI data model, DAX, dashboards and KPI validation                        |
| NBG-DLOT-012     | UAT and readiness        | Test strategy, test cases, defect management, cutover and benefits measurement |

## Technology and Tools

- MySQL 8
- Microsoft Power BI
- Power Query
- DAX
- Excel
- REST API concepts
- BPMN
- Draw\.io
- Jira-style Agile backlog management
- Markdown and GitHub

## Important Design and Control Principles

- Credit decisioning remains separate from the origination workflow.
- A technical failure must not be interpreted as a credit approval or decline.
- Duplicate callbacks must be handled idempotently.
- Material business actions must have appropriate audit evidence.
- Role-based access and least privilege must be enforced.
- Customer and document data must be protected.
- Migration must be controlled and reconciled.
- Reporting measures must have defined calculations and data lineage.
- Proposed business rules and service targets require validation and approval.

## Repository Structure

The repository is organised by project workstream:

- `00-Project-Overview`
- `01-Project-Governance`
- `02-Stakeholder-Discovery`
- `03-Business-Requirements`
- `04-Process-Modelling`
- `05-Data-Analytics-SQL`
- `06-Solution-Architecture`
- `07-Agile-Delivery`
- `08-Testing-and-UAT`
- `09-PowerBI-Dashboards`
- `10-Executive-Reporting`
- `11-Portfolio-Presentation`
- `12-Project-Reference`

## Portfolio Disclaimer

\- This is not an actual engagement, and nothing here represents an approved policy or completed UAT.

\- Designs, business rules, architecture decisions and targets are proposals. In a real engagement they would need validation by the relevant business and technical stakeholders.

\- Any regulatory references are my own research for illustration, not legal or compliance advice.

\- Any figures (costs, benefits, KPIs) are illustrative assumptions.

## Author

**Yvonne Obi**

Business Analysis | IT Project Management | Digital Transformation | Business Operations | Data Analytics

