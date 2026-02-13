# Designing Revenue Visibility in Low Data-Maturity Environments

## Executive Abstract

In low data-maturity SaaS environments, revenue exposure often remains driven by intuition rather than measurable risk indicators. Fragmented systems, duplicated financial aggregation, and the absence of structured inactivity monitoring create operational blind spots.

This project documents the design and implementation of a layered revenue visibility framework focused on:

- Data consolidation across disconnected systems  
- Separation of operational and financial truth  
- Standardized inactivity-based revenue risk modeling  
- Automated ingestion with governance controls  
- Executive-level metric reliability  

The objective was to transition from reactive revenue monitoring to structured, proactive risk visibility.

---

## Operational Context

The initial environment presented the following constraints:

- Multiple disconnected systems (CRM, automation platform, analytics reporting)
- No centralized data warehouse
- Manual spreadsheet consolidation
- Financial metric duplication across aggregation layers
- No inactivity-based revenue risk framework
- Executive reporting dependent on manual validation

These conditions limited proactive churn prevention and reduced confidence in financial reporting.

---

## Architectural Principles

The framework was designed following these principles:

- Define grain before defining metrics  
- Separate operational truth from financial truth  
- Preserve financial integrity at the source layer  
- Automate ingestion before insight generation  
- Model risk before reporting performance  
- Avoid duplication at aggregation layers  
- Minimize manual intervention  

These principles guided every structural decision throughout the implementation.

---

## Architecture Evolution

### Phase I – Manual Consolidation

Initial ingestion relied on script-based extraction and spreadsheet-level modeling. Early revenue aggregation and inactivity logic were introduced to provide preliminary visibility.

**Limitations identified:**

- Risk of duplication at metric layer  
- Currency ambiguity  
- Manual refresh dependencies  
- Overlapping inactivity window logic  

---

### Phase II – Structural Integrity Corrections

Key structural corrections included:

- Redefinition of dataset grain  
- Separation of operational vs financial layers  
- Detection and elimination of revenue duplication  
- Currency preservation at CRM reporting layer  
- Refinement of inactivity logic (7d / 14d / 30d windows)  

This phase prioritized financial accuracy and metric integrity.

---

### Phase III – Automation & Governance

The ingestion layer was redesigned using a native CRM data connector, eliminating custom scripts and improving reliability.

**Improvements included:**

- Automated ingestion of 25k+ rows  
- Removal of manual refresh dependencies  
- Standardized inactivity monitoring  
- Dashboard restructuring aligned to risk prioritization  
- Governance controls for integration monitoring  

This phase shifted the system from reactive monitoring to proactive revenue risk management.

---

## Data Model Overview

### Primary Grain

Account-level dataset.

### Core Dimensions

- Account ID  
- Customer Owner  
- Account Status (Active/Inactive)  
- Currency  
- Inactivity Windows (7d / 14d / 30d)  

### Revenue Metrics

- Total Account MRR  
- MRR at Risk (7d)  
- MRR at Risk (14d)  
- MRR at Risk (30d)  

### Risk Logic Example
```sql
SELECT
  account_id,
  total_mrr,
  CASE 
    WHEN rev_requests_7d = 0 THEN total_mrr
    ELSE 0
  END AS mrr_at_risk_7d
FROM revenue_mart;
```

### Technical Challenges & Decisions

Several technical challenges emerged during implementation:

- Overlapping inactivity windows generating metric ambiguity  
- Distinct count inconsistencies at the BI layer  
- Conditional formatting conflicts masking prioritization  
- Currency misalignment at aggregation layer  
- Duplication of financial metrics across sheets  
- Script-based ingestion reliability limitations  

Each issue was resolved by enforcing strict grain control, redefining metric logic, or shifting corrections to the source layer whenever possible.

---

## Operational Impact

The framework enabled:

- Transition from reactive to proactive revenue monitoring  
- Structured visibility into inactivity-based risk exposure  
- Increased executive trust in financial metrics  
- Reduced dependency on manual spreadsheet validation  
- Clear prioritization of at-risk accounts  

Revenue visibility shifted from intuition-based assessment to structured, measurable intelligence.

---

## Future Evolution

Planned evolution includes:

- Migration to SQL-based modeling  
- Introduction of raw / staging / mart architecture  
- Revenue mart formalization  
- Warehouse-driven risk logic  
- Direct BI-to-warehouse integration  

The long-term objective is to transition from spreadsheet-based modeling to scalable warehouse architecture.
