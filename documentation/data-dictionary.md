# Workbook Data Dictionary

## 1. Introduction

This document describes the main data structures used in the PHED Monthly Energy-Cap Automation workbook.

The workbook organises monthly source information, feeder mapping relationships, regional reporting records and processing audit information.

## 2. Feeder Mapping Table

**Worksheet:** `FEEDER_MAPPING`

The feeder mapping table connects feeder records from the published source documents to the corresponding regional reporting worksheets.

| Field | Description |
|---|---|
| `SOURCE_BUSINESS_UNIT` | Business unit name or identifier used in the source document. |
| `SOURCE_FEEDER` | Feeder name as presented in the source document. |
| `DESTINATION_SHEET` | Name of the regional worksheet receiving the mapped record. |
| `DESTINATION_FEEDER` | Feeder name used in the destination worksheet. |
| `ACTIVE` | Indicates whether the mapping record is active. |
| `DATA_ERA` | Identifies the applicable source-data period or mapping era. |

### Mapping purpose

The mapping table helps resolve differences between source feeder names and the names maintained in the regional reporting structure.

It also provides a central reference for identifying the correct destination for each source record.

## 3. Monthly Source Data

Monthly source worksheets contain the extracted energy-cap information.

The observed source fields include:

| Field | Description |
|---|---|
| `Business Unit` | Business unit associated with the source record. |
| `Feeder Name` | Feeder name reported in the source document. |
| `Non-MD Service Band` | Service-band classification in the source data. |
| `Cap (kWh)` | Energy-cap value expressed in kilowatt-hours. |

These records provide the source information used in feeder mapping and regional population.

## 4. Regional Reporting Worksheets

Regional worksheets organise energy-cap values by feeder and reporting month.

The regional structure supports retrieval of applicable monthly cap information for operational use.

The population process uses the destination worksheet and feeder relationships defined in `FEEDER_MAPPING`.

## 5. Import Log

**Worksheet:** `IMPORT_LOG`

The import log provides a record of document processing activities.

| Field | Description |
|---|---|
| `Time` | Date and time associated with the processing entry. |
| `File` | Name of the source file. |
| `Tab` | Monthly source worksheet associated with the processing activity. |
| `Status` | Processing outcome or status. |
| `Details` | Additional information about the processing activity or issue. |

The import log supports traceability and investigation of processing outcomes.

## 6. Validation Worksheet

**Worksheet:** `VALIDATION`

The validation worksheet provides a structured location for recording data quality issues.

The observed fields include:

| Field | Description |
|---|---|
| `BUSINESS_UNIT` | Business unit associated with the validation record. |
| `FEEDER` | Feeder associated with the issue. |
| `ISSUE_TYPE` | Category of the identified issue. |
| `EXPECTED_VALUE` | Expected value or condition. |
| `ACTUAL_VALUE` | Observed value or condition. |
| `RESOLUTION_STATUS` | Current resolution state. |

## 7. Import Report

**Worksheet:** `IMPORT_REPORT`

The import report presents the results of processing checks and identifies problems that require attention.

The inspected workbook includes a blocked-write outcome when problems are detected.

This provides a review point before regional data is updated.

## 8. Audit Worksheets

The workbook also contains detailed audit worksheets, including:

- `POST_APR23_DETAIL_AUDIT`
- `PARENT_FEEDER_CAP_AUDIT`
- `REGIONAL_PREVIEW_SUMMARY`
- `MISSING_FEEDER_MAPPING_CHECK`
- `PARENT_AUDIT_EXCEPTIONS`

These worksheets support investigation of mapping completeness, parent-feeder relationships and regional population results.

## 9. Data Relationships

The main data relationship can be summarised as follows:

1. Monthly source records contain the business unit, feeder and energy-cap information.
2. `FEEDER_MAPPING` connects source feeder records to their destination regional worksheets.
3. Validation and audit processes review the source-to-destination relationships.
4. Regional worksheets hold the resulting monthly cap information.
5. Import logs and audit worksheets provide supporting processing records.

## 10. Notes

This dictionary describes the workbook structure observed during project documentation.

It does not include actual feeder records, operational cap values or internal configuration settings.

Field descriptions should be reviewed if the workbook structure changes.
