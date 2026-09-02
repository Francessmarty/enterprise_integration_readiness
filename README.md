# Enterprise Integration Readiness & Business Value Engine

An Engineering proof of concept built in n8n to evaluate whether an enterprise opportunity is technically ready for integration and whether the operational value is strong enough to justify progressing to a POC.

The system combines technical discovery, payload validation, schema transformation, simulated API connectivity, technical readiness scoring and business value analysis to produce a structured recommendation, next action and human review decision.

The project answers two core questions:

1. Can this customer technically integrate?
2. Is the business value strong enough to justify moving forward?



# The Problem

Enterprise teams can spend significant technical and commercial resources evaluating integrations before they clearly understand whether an opportunity is both technically feasible and commercially worth prioritising.

Technical feasibility alone does not make an opportunity worth pursuing. Likewise, a strong business case does not remove integration blockers such as unavailable data, authentication failures, unsupported dependencies or incomplete payloads.

This project evaluates both dimensions before deeper POC investment.



# What I Built

I built an n8n based evaluation engine that:

* captures technical and operational discovery inputs;
* standardises discovery data into a reusable evaluation object;
* validates discovery completeness before technical evaluation begins;
* identifies missing information and generates follow-up discovery requirements;
* validates sample integration payloads;
* identifies missing, invalid and unsupported payload fields;
* maps source data into a target schema;
* simulates API connectivity outcomes;
* distinguishes successful requests, repairable validation failures and critical blockers;
* calculates a Technical Readiness Score;
* estimates the customer’s current operational burden;
* models the portion of that workload that may be addressable under POC assumptions;
* calculates a Business Value Score;
* evaluates technical readiness and business value independently;
* combines both dimensions through a decision matrix;
* generates a recommendation, reason and next action;
* routes higher-risk conditions through controlled human review;
* prepares a standardised final evaluation record;
* stores evaluation results in Google Sheets; and
* surfaces the results through a compact evaluation dashboard.



# Architecture

The workflow covers six main areas:

Discovery Intake → Integration Evaluation → Technical & Business Value Scoring → Recommendation → Human Review → Reporting

Technical feasibility and business value are evaluated independently before being combined into a POC recommendation.

![Enterprise Integration Readiness Architecture](screenshots/architecture.jpeg)


# Discovery Intake

The workflow begins with a technical discovery intake covering both customer integration requirements and operational business inputs.

Customer and Opportunity Inputs

The discovery process captures:

* Company Name
* Industry
* Primary Use Case
* Current Systems
* Current Integration Method
* API Availability
* Authentication Method
* Webhook Availability
* Sample Payload Availability
* Technical Owner Identification

# Operational Business Inputs

The workflow also captures:

* Monthly Transaction Volume
* Manual Handling Percentage
* Average Manual Handling Time
* Loaded Operations Cost per Hour
* Exception Rate
* Average Exception Resolution Time
* Estimated Volume Growth
* Number of Systems Involved
* Duplicate Data Entry
* Customer Impact of Delays
* Current Process Notes

These inputs become the basis for both technical and business-value evaluation.



# Discovery Completeness

Before evaluating the integration, the workflow checks whether enough usable discovery information exists to continue.

It distinguishes between:

* Missing information: a required discovery answer has not been supplied;
* Invalid information: a supplied value cannot be used; and
* Readiness gaps: a confirmed technical limitation is already known.

If important discovery information is missing, the workflow returns:

# Needs More Discovery

and identifies the information or follow-up questions required before evaluation can continue.

If the required information is available, the workflow continues to technical and business value evaluation.



# Integration Payload Validation

The workflow validates the supplied sample payload against the target integration requirements.

Checks include:

* required fields;
* data types;
* usable identifiers;
* timestamp formats;
* supported status values;
* required operational metadata;
* field naming;
* transformation requirements; and
* critical blockers.

The payload validation stage separates repairable integration issues from conditions that prevent the integration from progressing.



# Schema Transformation

The transformation layer demonstrates how customer data can be mapped into the target integration schema.

Examples include:

customerId → customer_id

and:

deliveryPostcode → delivery_postcode

The transformation logic identifies:

* fields mapped directly;
* fields renamed;
* fields requiring transformation; and
* required fields that are unavailable.



# API Connectivity Simulation

The proof of concept uses controlled connectivity outcomes rather than a production customer API.

Three API behaviours were simulated:

Scenario	Simulated Response	Interpretation
Integration Ready	HTTP 200	Request accepted
Fix Required	HTTP 400	Payload received but rejected because correction is required
Blocked	HTTP 401	Authentication or integration condition prevents progression

The workflow captures:

* HTTP status;
* response;
* failure reason;
* retryability; and
* blocker severity.

A validation failure is treated differently from a critical authentication or dependency failure.



# Technical Readiness

Technical readiness is scored out of 100 across five categories.

Category	Maximum Score
Data Readiness	25
API Readiness	25
Integration Complexity	20
Operational Ownership	15
Reliability / Event Model	15
Total	100

Classification

* 80 to 100: High Readiness
* 60 to 79: Moderate Readiness
* Below 60: Low Readiness

Critical conditions such as failed authentication, missing critical identifiers, unavailable required data or unsupported dependencies are also tracked independently from the numerical score.



# Business Value Model

The business value model estimates the current operational burden associated with the customer’s existing process.

Manual Work

The workflow calculates:

Manual Transactions per Month

Monthly Transactions × Manual Handling %

Manual Hours per Month

Manual Transactions × Handling Minutes ÷ 60

Estimated Current Manual Cost

Manual Hours × Loaded Operations Cost per Hour

Exception Work

The workflow also calculates:

Exception Volume

Monthly Transactions × Exception Rate

Exception Handling Hours

Exception Volume × Average Exception Resolution Time ÷ 60

Estimated Exception Handling Cost

Exception Handling Hours × Loaded Operations Cost per Hour

These figures represent current state operational estimates under the fictional discovery assumptions.



# Estimated Addressable Opportunity

The model does not assume that the entire current operational burden can be removed.

Instead, configurable POC assumptions are applied to estimate the portion of manual and exception work that may be addressable through automation.

For the main Northstar Commerce scenario, the model used:

* 50% of manual handling work addressable
* 40% of exception handling work addressable

The resulting outputs include:

* addressable manual transactions;
* addressable manual hours;
* addressable manual value;
* addressable exception volume;
* addressable exception hours;
* addressable exception value;
* gross addressable hours; and
* gross addressable value.

All addressable-value figures represent estimated opportunity under POC assumptions, not realised savings or verified ROI.



# Business Value Score

Business value is scored independently from technical readiness.

Category	Maximum Score
Operational Volume	25
Manual Work	25
Exception Burden	20
Growth / Scale Pressure	15
Customer / Service Impact	15
Total	100

Classification

* 80 to 100: High Business Value
* 60 to 79: Moderate Business Value
* Below 60: Low Business Value

The scoring framework is intentionally simple and transparent. It is a POC prioritisation model rather than a statistically validated financial model.



# Northstar Commerce Business Value Result

The primary Northstar Commerce discovery assumptions included:

* 50,000 monthly transactions;
* 25% requiring manual handling;
* 8 minutes average manual handling time;
* 30% exception rate;
* 20 minutes average exception-resolution time;
* 29% estimated transaction-volume growth; and
* High customer impact from delays.

The workflow produced:

* Business Value Score: 88/100
* Business Value Level: High

The model also estimated a gross addressable opportunity under the configured POC assumptions.

This represents estimated opportunity only and is not presented as realised ROI.



# Decision Framework

The workflow combines Technical Readiness and Business Value to determine the recommended next step.

Technical Readiness	Business Value	Recommendation
High	High	Prioritise POC
High	Moderate or Low	Validate Business Value Further
Moderate	High	Resolve Technical Blockers First
Moderate	Moderate	Validate Business Value Further
Moderate	Low	Do Not Prioritise
Low	High	Resolve Technical Blockers First
Low	Moderate or Low	Do Not Prioritise

A critical technical blocker prevents an opportunity from progressing directly to a POC even when estimated business value is high.

The four main recommendation outcomes are:

* Prioritise POC
* Resolve Technical Blockers First
* Validate Business Value Further
* Do Not Prioritise



# Human Review

The workflow treats its recommendation as decision support rather than final commercial approval.

A separate human-review control determines whether additional oversight is required.

Human review may be triggered by conditions such as:

* high business value combined with significant technical constraints;
* critical technical blockers;
* authentication failures;
* missing critical identifiers;
* unsupported integration dependencies;
* major data gaps; or
* incomplete assumptions requiring escalation.

Opportunities without these conditions can continue without mandatory review, although the generated recommendation is still not treated as final commercial approval.



# Test Scenarios

The workflow was initially tested using three integration scenarios against the same fictional Northstar Commerce business-value assumptions.

# Scenario 1  Integration Ready

The scenario used complete identifiers, supported formats, required metadata and successful connectivity conditions.

Result

* Technical Readiness: 87/100  High
* Business Value: 88/100  High
* Critical Blocker: False
* Recommendation: Prioritise POC

![Integration Ready](screenshots/integration_ready.png)

# Scenario 2  Fix Required

The scenario introduced repairable payload, formatting and schema-transformation issues together with a simulated HTTP 400 validation response.

Result

* Technical Readiness: 65/100  Moderate
* Business Value: 88/100  High
* Recommendation: Resolve Technical Blockers First

The workflow generated remediation actions including correcting invalid fields, supplying missing required data, completing required transformations and repeating validation.

![Fix Required](screenshots/fix_required.png)


# Scenario 3  Blocked

The scenario introduced:

* authentication failure;
* missing critical identifiers;
* unavailable required data; and
* an unsupported integration dependency.

Result

* Technical Readiness: 52/100  Low
* Business Value: 88/100  High
* Critical Blocker: True
* Recommendation: Resolve Technical Blockers First
* Human Review: Required

The result demonstrated that high estimated business value does not override material technical blockers.

![Blocked](screenshots/blocked.png)

## Additional Decision Logic QA

The original three scenarios primarily varied technical readiness while retaining the same high Business Value Score.

Two additional QA scenarios were therefore introduced to exercise the low business value branches of the decision matrix.

# High Readiness + Low Business Value

The technical conditions remained integration-ready while the operational value assumptions were deliberately reduced.

Result

* Technical Readiness: High
* Business Value: 36/100  Low
* Critical Blocker: False
* Recommendation: Validate Business Value Further
* Human Review: Not Required

This confirmed that technical feasibility alone does not automatically justify POC prioritisation.

![High Readiness Low Business Value](screenshots/high_readiness_low_business_value.png)

# Low Readiness + Low Business Value

The blocked technical conditions were combined with reduced business-value assumptions.

Result

* Technical Readiness: 52/100  Low
* Business Value: 36/100  Low
* Integration Gaps: 9
* Critical Blocker: True
* Recommendation: Do Not Prioritise
* Human Review: Required
* Next Action: Both technical and business value require reassessment.

This confirmed that recommendation logic and human review logic operate independently.

![Low Readiness Low Business Value](screenshots/low_readiness_low_business_value.png)

# Test Results

Scenario	Technical Readiness	Business Value	Recommendation	Human Review	Result
Integration Ready	87  High	88  High	Prioritise POC	Not Required	PASS
Fix Required	65  Moderate	88  High	Resolve Technical Blockers First	Required	PASS
Blocked	52  Low	88  High	Resolve Technical Blockers First	Required	PASS
High Readiness + Low Business Value	High	36  Low	Validate Business Value Further	Not Required	PASS
Low Readiness + Low Business Value	52  Low	36  Low	Do Not Prioritise	Required	PASS

See test_results.md for the complete test record.



# Evaluation Storage

After recommendation and human-review logic are complete, the workflow prepares a standardised evaluation record and appends it to Google Sheets.

The stored record includes:

* evaluation ID;
* company and use case;
* Technical Readiness Score and classification;
* Business Value Score and classification;
* monthly transaction volume;
* manual handling rate;
* estimated manual hours and cost;
* exception rate and cost;
* estimated addressable hours and value;
* integration gap count;
* critical blocker status;
* recommendation;
* next action;
* human review requirement and status; and
* evaluation timestamp.



# Evaluation Dashboard

Evaluation results stored in Google Sheets feed a compact reporting dashboard.

The dashboard tracks:

* Customers Evaluated
* High Technical Readiness
* High Business Value
* POCs Recommended
* Technical Blockers
* Average Technical Readiness Score
* Estimated Addressable Hours
* Estimated Addressable Value

The dashboard contains three supporting charts:

* Evaluation Recommendation Distribution
* Technical Readiness vs Business Value
* Top Integration Blockers

The dashboard is intentionally compact and designed to support rapid evaluation rather than operate as a full BI platform.

![Dashboard](screenshots/dashboard.png)

# Workflow

The exported n8n workflow is available at:

workflow/integration_readiness.json

The public workflow export was reviewed to ensure that passwords, API tokens, OAuth secrets and other private credentials were not included.



# Repository Structure

```text
enterprise_integration_readiness/
│
├── README.md
├── test_results.md
├── .gitignore
│
├── workflow/
│   └── integration_readiness.json
│
├── sample_data/
│   ├── integration_ready.json
│   ├── fix_required.json
│   ├── blocked.json
│   ├── qa_high_readiness_low_business_value.json
│   └── qa_low_readiness_low_business_value.json
│
├── schemas/
│   └── target_schema.json
│
└── screenshots/
    ├── architecture.png
    ├── dashboard.png
    ├── workflow_overview.png
    ├── integration_ready.png
    ├── fix_required.png
    ├── blocked.png
    ├── high_readiness_low_business_value.png
    └── low_readiness_low_business_value.png
```

![Workflow Overview](screenshots/workflow_overview.png)

# Key Design Decisions

Separate Technical Feasibility from Business Value

Technical readiness and business value are evaluated independently before being combined.

This prevents a technically easy integration from automatically being treated as worth pursuing and prevents a high value opportunity from bypassing material technical blockers.

Preserve Human Judgement

The system produces recommendations, reasons and next actions but does not treat those recommendations as final commercial decisions.

Distinguish Critical Blockers from Numerical Scores

Critical integration conditions are captured independently from the overall readiness score so that a numerical result cannot hide a material technical dependency.

Estimate Opportunity Rather Than Claim ROI

The business model estimates addressable operational opportunity under supplied or simulated assumptions.

It does not claim realised savings, verified ROI or guaranteed financial outcomes.

Keep the POC Intentionally Compact

The objective was not to build a production integration platform.

The project demonstrates the technical and business evaluation logic a Solutions Engineer could use before deciding whether an enterprise opportunity justifies deeper POC investment.



# Limitations

This project is a proof of concept.

* Northstar Commerce and all customer information are fictional.
* Operational inputs and business assumptions are simulated.
* Technical readiness scoring is a configurable POC framework rather than a universal integration-readiness standard.
* Business value scoring uses rule-based thresholds rather than a statistically validated financial model.
* API responses, authentication failures and unsupported dependencies are simulated.
* No production customer API was used.
* Estimated addressable value is not realised ROI.
* Manual and exception workloads may overlap.
* Scoring weights would require validation against real customer discovery and historical outcomes.
* Production security, privacy, legal and compliance reviews are outside the scope of this POC.
* Final technical and commercial decisions remain subject to human judgement.



# Production Evolution

A production version could extend the POC with:

* Salesforce or HubSpot opportunity and account data;
* reusable technical-discovery questionnaires;
* customer specific readiness models;
* customer specific business value models;
* automated API document and schema ingestion;
* customer sandbox connectivity;
* automated integration test harnesses;
* historical operational data;
* security questionnaire integration;
* formal approval workflows;
* automated technical evaluation reports;
* validated ROI models; and
* historical analysis of evaluation and POC outcomes.

The current POC intentionally stops before implementing these capabilities.

Its purpose is to demonstrate a transparent and controlled enterprise integration evaluation framework rather than reproduce a full enterprise presales platform.



# What This Project Demonstrates

This project demonstrates Solutions Engineering capabilities across:

* technical discovery;
* API and integration reasoning;
* payload validation;
* schema transformation;
* integration gap analysis;
* API connectivity testing;
* exception and blocker handling;
* technical readiness assessment;
* operational value modelling;
* business value scoring;
* decision support design;
* human in the loop workflows;
* controlled escalation;
* n8n automation;
* Google Sheets reporting;
* dashboard design;
* QA; and
* POC documentation.

The core principle behind the project is:

Can we integrate and is the integration worth prioritising?

The system turns those two questions into a structured, explainable evaluation before deeper POC investment.


# Author

Frances Ehinor
[francesbuilds.com](https://francesbuilds.com)
