# Validation and Exception Handling

## 1. Introduction

Data validation is an important part of the PHED Monthly Energy-Cap Automation workflow.

The automation must ensure that extracted monthly records are correctly matched to regional feeders before destination worksheets are updated.

The validation process helps identify incomplete mappings, missing source information, duplicate records and conflicting values.

## 2. Validation Objectives

The validation process is designed to:

- Identify source feeders without corresponding mapping records.
- Detect mapped feeders missing from monthly source documents.
- Identify duplicate or conflicting source records.
- Detect missing or invalid energy-cap values.
- Check destination records before updates.
- Support accurate monthly and regional population.
- Maintain an audit trail for identified issues.

## 3. Main Exception Categories

| Exception | Description | Required review |
|---|---|---|
| Unmapped feeder | A source feeder does not have a matching mapping record. | Review the source business unit and feeder against `FEEDER_MAPPING`. |
| Missing source feeder | An active mapped feeder is not found in the monthly source data. | Confirm whether the feeder was omitted, renamed or not applicable for that reporting period. |
| Duplicate source record | A feeder appears more than once in the extracted source data. | Review duplicate records and determine the correct source value. |
| Invalid cap value | The extracted cap is missing or invalid. | Check the original source document and extraction result. |
| Conflicting destination value | The destination already contains a different value. | Compare the source and destination records before deciding whether an update is appropriate. |
| Month alignment issue | The source reporting period does not match the intended destination period. | Verify the source document title and applicable reporting month. |

## 4. Pre-Write Validation

The workflow includes processing checks before regional population.

The `IMPORT_REPORT` worksheet provides a location for reviewing identified problems.

The inspected workbook contained a blocked-write result indicating that no values were written when problems were detected.

This is an important control because it prevents a processing run with unresolved issues from proceeding as though it were successful.

The precise conditions that trigger the block should be confirmed against the deployed Apps Script.

## 5. Parent-Feeder Validation

The regional population process follows a parent-feeder structure.

Validation should consider:

- Whether the destination parent feeder exists.
- Whether the source feeder maps to the correct parent.
- Whether a child feeder is being treated incorrectly as an independent parent.
- Whether an inherited child-feeder value agrees with the applicable parent-feeder cap.

This supports consistent treatment of feeder relationships during regional population.

## 6. Exception Review Process

The recommended review sequence is:

1. Confirm the source document and reporting month.
2. Review the extracted source records.
3. Check feeder names and business-unit identification.
4. Investigate unmapped source feeders.
5. Review mapped feeders missing from the source.
6. Resolve duplicate and conflicting records.
7. Verify existing destination values.
8. Review the validation and import reports.
9. Proceed with regional population only when the applicable checks permit it.
10. Review the import log and audit worksheets after processing.

## 7. Audit and Traceability

The workbook provides several areas for reviewing processing outcomes.

These include:

- `IMPORT_LOG`
- `VALIDATION`
- `IMPORT_REPORT`
- `POST_APR23_DETAIL_AUDIT`
- `PARENT_FEEDER_CAP_AUDIT`
- `REGIONAL_PREVIEW_SUMMARY`

Together, these worksheets support investigation of processing issues and review of regional population results.

## 8. Why These Controls Matter

Without validation, incorrect feeder mappings or incomplete source records could result in inaccurate regional reporting information.

The validation process provides a review mechanism before updates are applied and helps maintain consistency between monthly source records and regional reporting worksheets.

## 9. Limitations

This document describes the validation categories and review approach supported by the workbook structure.

The exact thresholds, blocking conditions, automated correction rules and exception-resolution procedures must be checked against the deployed Apps Script before being treated as a complete technical specification.
