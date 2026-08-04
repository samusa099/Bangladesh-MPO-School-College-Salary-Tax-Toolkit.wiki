# Validation and Release Gates

## Current status

The project is currently in Beta.

## Required before Verified release

- 20–30 deterministic formula test cases
- At least 10 anonymized official salary-row reconciliations
- Source-linked rules with effective dates
- Formula-cell protection before public release
- MPO/payroll practitioner review
- Tax practitioner review
- No VBA in version 1
- Excel 2019-compatible core formulas

## Validation levels

### Draft

Initial workbook or documentation build.

### Beta

Workbook is usable for testing, but some rules may remain editable or pending verification.

### Verified

All release gates are met.

## Formula error scan

Before release, scan for:

```text
#REF!
#VALUE!
#DIV/0!
#NAME?
#N/A
```

## Public data requirement

No real personal payroll records should be published. Use synthetic or anonymized examples only.
