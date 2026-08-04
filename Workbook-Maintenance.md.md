# Workbook Maintenance

## When to update

Update the workbook when:

- NBR tax rules change
- MPO salary rules change
- Allowance rates change
- Deduction rules change
- Workbook formulas are corrected
- Validation cases are expanded
- New sector package is added

## Update process

1. Review official source.
2. Add or update source register entry.
3. Update rule table.
4. Update formula.
5. Add test case.
6. Run formula error scan.
7. Update documentation.
8. Update changelog.
9. Create new versioned release.

## Versioning

Use semantic-style versioning:

```text
v0.1.2
v0.1.3
v0.2.0
v1.0.0
```

## Tax-year management

Do not overwrite a previous tax-year workbook. Create a new workbook for a new tax year.
