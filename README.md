# PHED Monthly Energy-Cap Automation

**Automating monthly energy-cap data extraction, feeder mapping, validation and regional reporting.**

![Project Type](https://img.shields.io/badge/Project-Business%20Process%20Automation-2563EB)
![Tools](https://img.shields.io/badge/Tools-Google%20Apps%20Script%20%7C%20Google%20Sheets-101C35)
![Status](https://img.shields.io/badge/Status-Implemented-success)

## 1. Project Overview

The PHED Monthly Energy-Cap Automation project was developed to streamline the processing and distribution of monthly energy-cap information published by the Nigerian Electricity Regulatory Commission (NERC).

The solution automates the extraction of monthly energy-cap records from source documents, standardises feeder information, maps source feeders to their corresponding regional reporting sheets, validates records and populates the appropriate monthly cap values.

The resulting structured information makes applicable NERC energy caps easier to retrieve during customer billing enquiries and bill reconciliation.

## 2. Business Problem

Monthly energy-cap information is published in source documents that must be processed and aligned with the electricity distribution company's feeder structure.

The manual process involves several activities:

- Extracting feeder names and energy-cap values from monthly documents.
- Identifying the correct business unit and feeder.
- Matching source feeder names with regional reporting structures.
- Identifying missing or unmatched feeder records.
- Checking existing monthly values for inconsistencies.
- Updating multiple regional spreadsheets.

Performing these activities manually across several reporting periods creates repetitive work and increases the possibility of mapping errors, missing records and inconsistent spreadsheet updates.

## 3. Project Objectives

The automation was designed to:

1. Reduce repetitive manual processing of monthly energy-cap documents.
2. Extract and organise information from PDF and CSV source files.
3. Standardise feeder and business-unit information.
4. Map source feeder records to the correct regional reporting sheets.
5. Validate records before updating destination sheets.
6. Maintain processing logs and audit information.
7. Make monthly energy-cap information easier to access for billing enquiries and reconciliation.

## 4. Solution Approach

The solution uses Google Apps Script and Google Workspace tools to manage the monthly processing workflow.

### Processing workflow

1. **Document intake:** Monthly NERC energy-cap documents are received through a designated Google Drive folder.
2. **Data extraction:** CSV files are processed as structured data, while PDF documents are processed through document extraction and OCR where required.
3. **Data standardisation:** Business-unit names, feeder names and reporting periods are standardised.
4. **Feeder mapping:** Source records are matched against a maintained feeder mapping table.
5. **Data validation:** The workflow checks for missing mappings, missing source records, duplicate entries and conflicting destination values.
6. **Regional population:** Validated monthly energy-cap values are transferred to the appropriate regional reporting sheets.
7. **Audit and exception handling:** Processing outcomes and identified issues are recorded for review.

## 5. System Workflow

The following diagram illustrates the end-to-end processing workflow.

![Energy Cap Workflow](diagrams/PHED_Energy_Cap_Workflow.png)

## 6. System Architecture

The automation connects Google Drive, Google Apps Script and Google Sheets to process source documents and distribute validated information.

![System Architecture](diagrams/PHED_Energy_Cap_Architecture.png)

### Main components

| Component | Responsibility |
|---|---|
| Google Drive | Stores incoming, processed and error documents |
| Google Apps Script | Coordinates the automation workflow |
| PDF/CSV extraction | Retrieves monthly feeder and energy-cap records |
| Feeder mapping table | Connects source feeders to regional destination feeders |
| Validation process | Identifies missing, duplicate and conflicting records |
| Google Sheets | Stores monthly source records and regional reporting data |
| Import logs and audit sheets | Record processing outcomes and support investigation |

## 7. Feeder Mapping and Data Validation

Feeder mapping is a central part of the solution.

Source feeder names do not always correspond directly with the names used in regional reporting sheets. A maintained mapping table connects the source business unit and feeder to the appropriate destination worksheet and feeder.

The mapping process supports consistent identification and placement of monthly energy-cap values.

![Feeder Mapping and Validation](diagrams/PHED_Feeder_Mapping_Validation.png)

### Parent and child feeder handling

The regional population process follows a parent-feeder approach.

- Parent feeders are the primary destination records.
- Child feeders are not treated as independent parent mappings.
- Where applicable, child feeders inherit the energy-cap value of their parent feeder.

This approach maintains consistency between the feeder hierarchy and the regional reporting structure.

### Validation controls

The workbook includes validation and audit areas for reviewing:

- Unmapped source feeders.
- Mapped feeders missing from source documents.
- Duplicate source feeder records.
- Missing or invalid energy-cap values.
- Conflicting destination values.
- Month alignment and regional population issues.

The import reporting process also provides a blocked-write outcome when validation problems are detected, preventing values from being written where review is required.

## 8. Implementation Evidence

The following screenshots provide examples of the workbook structure and processing outputs.

### Monthly Source Data

Shows the extracted monthly energy-cap records.

![Monthly Source Data](screenshots/monthly-source-data.png)

### Feeder Mapping

Shows how source business units and feeder names are linked to regional destination sheets.

![Feeder Mapping](screenshots/feeder-mappig.png)

### Regional Population

Shows the destination regional reporting structure containing monthly energy-cap information.

![Regional Population](screenshots/regional-sheet.png)

### Validation and Audit

Shows the workbook's validation and processing audit structure.

![Validation and Audit](screenshots/validation-audit.png)

## 9. Tools and Technologies

| Technology | Application |
|---|---|
| Google Apps Script | Workflow automation and spreadsheet processing |
| Google Sheets | Source data organisation, mapping, validation and regional reporting |
| Google Drive | Document storage and file organisation |
| OCR | Extraction of information from PDF documents |
| CSV processing | Structured source data extraction |
| Data validation | Identification of incomplete and inconsistent records |

## 10. Business Value

The automation provides several operational benefits:

- **Improved accessibility:** Monthly NERC energy-cap information is organised in regional reporting sheets for easier retrieval.
- **Reduced repetitive processing:** Document extraction, feeder mapping and spreadsheet population are handled through an automated workflow.
- **Improved data consistency:** Standardised feeder mapping supports consistent placement of energy-cap values.
- **Data quality controls:** Validation checks help identify incomplete or conflicting records before regional updates.
- **Traceability:** Import logs and audit worksheets provide records for reviewing processing outcomes.
- **Billing support:** Structured access to monthly energy-cap information supports customer billing enquiries and bill reconciliation.

## 11. Project Documentation and Case Study

The technical documentation is organised in the `documentation/` folder:

- [Technical overview](documentation/technical-overview.md)
- [Workbook data dictionary](documentation/data-dictionary.md)
- [Validation and exception handling](documentation/validation-and-exception-handling.md)

A separate visual case study is available at [case-study/index.html](case-study/index.html). It brings together the business context, workflow diagrams, implementation screenshots and technical documentation links.

## 12. Data Source

The monthly energy-cap information is published by the Nigerian Electricity Regulatory Commission (NERC).

**Source:** [NERC Official Website](https://nerc.gov.ng/)

## 13. Repository Structure

```text
phed-energy-cap-automation/
│
├── README.md
│
├── documentation/
│   ├── technical-overview.md
│   ├── data-dictionary.md
│   └── validation-and-exception-handling.md
│
├── diagrams/
│   ├── PHED_Energy_Cap_Workflow.png
│   ├── PHED_Energy_Cap_Architecture.png
│   └── PHED_Feeder_Mapping_Validation.png
│
├── screenshots/
│   ├── monthly-source-data.png
│   ├── feeder-mappig.png
│   ├── regional-sheet.png
│   ├── validation-audit.png
│   └── import-log.png
│
└── case-study/
    └── index.html
```

## 14. Project Scope and Source Code

The project documentation focuses on the business problem, automation workflow, data processing methodology, validation controls and operational application.

The production Google Apps Script source code is not included in this public repository.

The diagrams are workflow and architecture illustrations. The screenshots provide examples of the implemented workbook structure.

---

**Project Focus:** Data Processing | Business Process Automation | Data Quality | Operational Reporting

**Developed as part of operational process improvement at Port Harcourt Electricity Distribution Plc (PHED).**
