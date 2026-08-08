# Automated CBORD Supply and Resale Transaction Reconciliation

**Automated cleaning, aggregation, and zero-balance reconciliation of inter-unit supply and resale transactions using CBORD data.**

> **Repository format:** This repository is a documentation-based technical case study. It does not publish production source code, original institutional transaction data, proprietary configurations, or internal identifiers. Public-facing dining-location names are retained for context; all unit codes, transaction amounts, transaction relationships, formulas, and totals shown in the demonstration are synthetic.

## Project Summary

| Item | Description |
|---|---|
| Enterprise-system context | CBORD Foodservice Suite |
| Source format | Semi-structured text reports |
| Core challenge | Clean and reconcile inter-unit supply and resale activity |
| Accounting logic | Each internal transfer has an offsetting sending and receiving side |
| Receiving side | Positive amount |
| Sending side | Negative amount |
| Primary control | Institution-wide Supply total = $0 and Resale total = $0 |
| Output | Clean Excel reconciliation report by operating unit |
| Auditability | Formula-level traceability to the positive and negative transactions behind each result |

## 1. Institutional Need

Campus dining operations can involve frequent internal transfers of food, supplies, and resale items among restaurants, production units, and inventory locations.

A location may:

- Send items to other locations
- Receive items from other locations
- Both send and receive during the same reporting period

Each internal transfer has two financial sides. The receiving location records a positive amount, while the sending location records an equal negative amount.

For example:

```text
Central Production  ->  Restaurant A

Central Production     -$2,500
Restaurant A            +$2,500
                         -------
Net effect                  $0
```

Across the full transaction population, every internal transfer should therefore offset somewhere else in the system.

The objective of this project is to independently reconstruct those movements and verify that both **Supply** and **Resale** activity reconcile to zero.

## 2. Source-Data Challenge

The source data is delivered in text-based reports rather than in clean analytical tables.

Before reconciliation, the workflow must transform the raw reports into structured records suitable for analysis.

Typical preparation steps include:

- Parsing semi-structured text
- Removing report headers, blank lines, and non-data artifacts
- Identifying transaction rows
- Standardizing location and unit fields
- Converting monetary text to numeric values
- Preserving positive and negative signs
- Separating Supply and Resale activity
- Grouping transactions by operating unit
- Reconstructing clean Excel-ready output

This data-preparation layer is important because a reconciliation result is only reliable if the underlying transaction data has been interpreted consistently.

## 3. Reconciliation Model

The project applies a zero-sum control separately to Supply and Resale activity.

For each transaction:

```text
Receiving Unit = +Amount
Sending Unit   = -Amount
```

Therefore, when all related transfers are present and classified correctly:

```text
Sum of Supply Transfers = $0
Sum of Resale Transfers = $0
```

At the individual-unit level, the report shows each location's net activity after combining its incoming and outgoing transactions.

At the institution-wide level, the control totals confirm whether all internal movements offset correctly.

This creates two layers of review:

1. **Unit-level traceability** — shows the net inflow or outflow associated with each location.
2. **Institution-wide reconciliation** — verifies that all internal activity nets to zero.

## 4. Processing Workflow

The generalized workflow is:

```text
CBORD Text Reports
        |
        v
Parse Semi-Structured Text
        |
        v
Remove Non-Transaction Content
        |
        v
Normalize Unit and Amount Fields
        |
        v
Separate Supply and Resale Activity
        |
        v
Preserve Positive / Negative Direction
        |
        v
Aggregate Transactions by Unit
        |
        v
Generate Excel Reconciliation Report
        |
        v
Validate Supply Total = $0
Validate Resale Total = $0
```

The workflow effectively creates an independent analytical control layer alongside the enterprise system by reprocessing and reconciling the transaction population outside the original report format.

## 5. Excel Output and Formula-Level Traceability

The final output is a clean Excel reconciliation report showing the net Supply and Resale activity for participating operating units.

The workbook provides:

- Unit name
- Synthetic unit code
- Net transaction amount
- Separate Supply and Resale sections
- Reconciliation control totals
- Excel formulas that retain the individual positive and negative transaction components

The formula visibility is particularly useful.

A reviewer can select a report cell and inspect the underlying Excel formula to see the individual incoming and outgoing entries that produced the displayed result.

This provides **formula-level audit traceability** rather than presenting only a static total.

It makes it easier to:

- Trace inflows and outflows
- Review the composition of a unit's balance
- Identify unexpected transactions
- Investigate unmatched activity
- Verify the automated aggregation
- Reconcile source activity to the final report

## 6. Synthetic Reconciliation Demonstration

The following report demonstrates the final Excel-style output for one monthly reporting period.

![Synthetic CBORD supply and resale reconciliation report](images/01-synthetic-supply-resale-reconciliation-report.png)

### What the Demonstration Shows

The report contains two independently reconciled sections:

- **Resale Transfers**
- **Supply Transfers**

Each section lists participating dining and food-service units with a synthetic unit code and a synthetic net transaction amount.

Public-facing dining-location names are retained to show the real operational setting of the methodology. All financial values, unit codes, transfer relationships, and formulas are fictional.

Some units have positive balances, some have negative balances, and some may participate in both Supply and Resale activity.

The important control result appears at the bottom of each section:

```text
Resale Transfers Total = $0.00
Supply Transfers Total = $0.00
```

The two zero balances demonstrate that the synthetic internal transactions have been fully offset across the participating units.

## 7. Control and Exception Logic

The expected outcome is:

```text
Supply Total = $0
Resale Total = $0
```

A non-zero result would indicate that the transaction population requires further review.

Potential causes could include:

- Missing offsetting entry
- Duplicate transaction
- Incorrect positive/negative sign
- Incorrect unit assignment
- Misclassification between Supply and Resale
- Incomplete source report
- Parsing or formatting anomaly

The report therefore serves not only as a summary of activity but also as an independent reconciliation control.

## 8. Institutional Value

The workflow improves the usability and control of inter-unit transaction data by:

- Converting difficult text reports into structured analytical data
- Standardizing transaction treatment across many operating units
- Preserving both incoming and outgoing activity
- Reconciling Supply and Resale independently
- Providing clear zero-balance control totals
- Making transaction flows easier to trace
- Preserving calculation logic through Excel formulas
- Reducing repetitive manual reconciliation
- Supporting quicker investigation of discrepancies
- Providing an additional accuracy check outside the source-system report

The result is a repeatable process that improves both operational visibility and reconciliation reliability.

## 9. Transferability to Other Public Institutions

The underlying methodology is transferable to other public universities and public institutions that manage internal transfers among departments, dining units, inventories, auxiliary operations, or other organizational units.

Transferable methods include:

- Semi-structured text parsing
- Data cleaning and normalization
- Transaction classification
- Sign-preserving aggregation
- Sender/receiver reconciliation
- Zero-sum validation
- Formula-level traceability
- Exception identification
- Excel reconciliation reporting

Implementation at another institution would require adaptation to its:

- Source-report structure
- Enterprise-system configuration
- Location and unit coding
- Transaction classifications
- Internal transfer rules
- Reconciliation requirements
- Reporting and control procedures

The transferable value lies in the reconciliation methodology, data-processing logic, validation framework, and reporting design.

## 10. Technologies and Methods

- CBORD Foodservice Suite
- Text-file parsing
- Data cleaning and normalization
- Transaction classification
- Positive/negative sign preservation
- Unit-level aggregation
- Inter-unit reconciliation
- Zero-sum validation
- Excel report generation
- Formula-level transaction traceability
- Exception-based review

## Confidentiality Notice

Public-facing dining-location names are retained for illustrative context.

All unit codes, transaction values, transfer relationships, formulas, totals, and other financial information displayed in this repository are synthetic and do not represent actual institutional transactions.

This repository does not contain original institutional transaction data, employer-owned source code, proprietary CBORD configurations, confidential account information, internal credentials, or nonpublic operational identifiers.
