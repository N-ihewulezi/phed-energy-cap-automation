# Technical Overview

## 1. Introduction

The PHED Monthly Energy-Cap Automation is a spreadsheet-based automation workflow developed to process monthly energy-cap information published by the Nigerian Electricity Regulatory Commission (NERC).

The solution uses Google Apps Script, Google Drive and Google Sheets to organise source documents, extract monthly records, map feeder information, validate data and populate regional reporting sheets.

The purpose is to make applicable monthly energy-cap information easier to retrieve during billing enquiries and bill reconciliation.

## 2. System Components

| Component | Description |
|---|---|
| Google Drive | Provides storage and organisation for incoming, processed and error documents. |
| Google Apps Script | Coordinates document processing, data transformation, mapping and spreadsheet updates. |
| PDF extraction and OCR | Supports the extraction of tabular information from PDF documents. |
| CSV processing | Reads structured monthly source records. |
| Google Sheets | Stores extracted source data, feeder mappings, regional records and audit information. |
| Feeder mapping table | Connects source feeder records to their corresponding regional destinations. |
| Validation and audit worksheets | Support data quality checks and processing reviews. |

## 3. Processing Architecture

The workflow follows these major stages:

### 3.1 Source Document Intake

Monthly energy-cap documents are received and organised through designated Google Drive folders.

The folder structure separates documents awaiting processing from successfully processed documents and files requiring attention.

### 3.2 Data Extraction

The workflow supports two source formats:

- **PDF:** Information is extracted from PDF documents, using OCR where required.
- **CSV:** Structured records are read directly from CSV files.

Extracted records are organised into monthly source worksheets for subsequent processing.

### 3.3 Data Standardisation

Source records are prepared for consistent matching.

This includes standardising feeder names, business-unit identifiers and reporting-period labels.

Standardisation is important because the feeder names in published source documents may differ from the names maintained in regional reporting sheets.

### 3.4 Feeder Mapping

The feeder mapping table connects source records to their corresponding regional destinations.

The mapping process uses the source business unit and feeder name to identify:

- The destination regional worksheet.
- The corresponding destination feeder.
- Whether the mapping is active.
- The applicable data period or mapping era.

### 3.5 Data Validation

Before regional population, the workflow checks records for mapping and data quality issues.

Examples include missing mappings, missing source records, duplicate entries, invalid cap values and conflicting destination values.

### 3.6 Regional Population

Validated monthly cap values are transferred to the appropriate regional reporting worksheets.

The population process follows the parent-feeder structure maintained in the mapping and reporting design.

### 3.7 Logging and Audit

Processing outcomes and identified issues are recorded in the workbook's import log, validation and audit worksheets.

These records support review and investigation when a source document or regional update requires attention.

## 4. Workbook Organisation

The workbook contains several groups of worksheets.

| Worksheet or group | Purpose |
|---|---|
| Monthly source tabs | Store extracted monthly energy-cap records. |
| Regional worksheets | Hold monthly energy-cap values by regional feeder. |
| `FEEDER_MAPPING` | Maintains source-to-destination feeder relationships. |
| `CONFIG` | Holds workflow configuration settings. |
| `IMPORT_LOG` | Records processing activities and outcomes. |
| `VALIDATION` | Provides a structured record of data quality issues. |
| `IMPORT_REPORT` | Presents processing checks and reported problems. |
| Audit worksheets | Support detailed review of feeder mapping and regional population. |

## 5. Parent and Child Feeder Structure

The regional population process follows a parent-feeder approach.

Parent feeders are the primary destination records. Child feeders are not treated as independent parent mappings.

Where applicable, child feeders inherit the energy-cap value assigned to their parent feeder.

This rule is important when maintaining consistent cap information across the feeder hierarchy.

## 6. Operational Considerations

The following areas should be reviewed when maintaining the workflow:

- Accuracy of extracted source records.
- Correctness of feeder mapping entries.
- Alignment between source and target reporting periods.
- Completeness of monthly source information.
- Existing destination values before updates.
- Processing errors and unresolved validation issues.
- Changes to the regional feeder structure.

## 7. Scope and Limitations

This document describes the system architecture and processing approach based on the project workbook and documented workflow.

It does not reproduce the production Google Apps Script implementation.

Exact function names, trigger schedules, retry behaviour and detailed validation thresholds should be confirmed against the deployed script before being treated as formal technical specifications.
