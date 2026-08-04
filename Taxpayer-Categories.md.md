# Taxpayer Categories

The workbook includes a `TAXPAYER_CATEGORIES` sheet to compare Tax Year 2026–27 category thresholds.

## Supported categories

| Category | Threshold |
|---|---:|
| General male below 65 | BDT 400,000 |
| Female taxpayer | BDT 450,000 |
| Male taxpayer aged 65+ | BDT 450,000 |
| Female taxpayer aged 65+ | BDT 450,000 |
| Third-gender taxpayer | BDT 525,000 |
| Person with disability | BDT 525,000 |
| Gazetted wounded freedom fighter | BDT 550,000 |
| Gazetted July fighter | BDT 550,000 |

## Dependent disability adjustment

Eligible disabled child/dependent threshold addition:

```text
BDT 50,000
```

Only one taxpayer parent should claim the same dependent adjustment.

## Important interpretation

Female status and age 65+ do not combine into a doubled threshold. A female taxpayer aged 65+ uses the applicable higher/special category threshold, not both added together.

## Workbook mapping

The selected category in `USER_INPUT` drives the threshold used in `TAX_CALCULATION`.
