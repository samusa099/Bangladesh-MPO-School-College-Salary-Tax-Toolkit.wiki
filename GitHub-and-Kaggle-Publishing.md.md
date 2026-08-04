# GitHub and Kaggle Publishing

## Platform roles

### GitHub

GitHub is the engineering workspace.

Use GitHub for:

- Workbook source management
- Documentation
- Research notes
- Formula methodology
- Validation cases
- Issue tracking
- Release notes
- Version history

### Kaggle

Kaggle is the clean public distribution package.

Use Kaggle for:

- Final workbook
- Compact user guide
- Metadata
- Validation cases
- Preview images
- Notebook demonstration

## Do not mix packages

The Kaggle distribution should not contain unnecessary engineering files.

The GitHub repository should contain the full engineering and documentation structure.

## Recommended GitHub root structure

```text
assets/
data/
docs/
excel/
notebooks/
release/
tests/
README.md
LICENSE
CITATION.cff
```

## Recommended Kaggle structure

```text
01_REFERENCE_TABLES/
02_EXCEL_TOOLS/
03_VALIDATION_CASES/
04_NOTEBOOK/
05_USER_GUIDES/
06_PREVIEWS/
metadata/
dataset-metadata.json
README.md
```

## Release rule

Do not overwrite old tax-year releases. Create a new versioned release for each tax year.
