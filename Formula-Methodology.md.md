# Formula Methodology

## Design principle

The workbook follows a transparent formula-first model:

```text
User input → Rule table → Monthly calculation → Annual summary → Tax estimate → Dashboard
```

## Salary calculation

The current workbook uses the employee's basic salary and grade to estimate:

- House rent
- Special facility
- Other allowance assumptions
- Deductions
- Monthly gross salary
- Net salary

## House rent

Current MVP logic:

```excel
MAX(Basic Salary × 15%, 2000)
```

## Special facility

Current MVP logic:

```text
Grades 1–9: 10% of basic salary
Grades 10–20: 15% of basic salary, minimum BDT 1,500
```

## Tax calculation

Tax calculation uses:

- Taxable income
- Taxpayer category threshold
- Progressive slab calculation
- Minimum tax
- New taxpayer flag
- Editable rebate/exemption assumptions

## Category threshold

The taxpayer category selected in `USER_INPUT` determines the tax-free threshold.

## Beta items

Some items remain editable because their exact verified rule extraction is still pending:

- Medical allowance
- Festival allowance
- Baishakhi allowance
- Welfare deduction
- Retirement deduction
- Salary exemption treatment
- Tax rebate assumptions

## Verification rule

A formula should not be marked verified unless it has:

- Source ID
- Extracted rule
- Effective date
- Validation case
- Review status
