# Contributing Guidelines

Thank you for your interest in contributing to the KPI Dictionary & Data Quality Contract: Retail Sales project!

Contributions are welcome, whether they involve improving documentation, fixing issues, enhancing data quality checks, refining KPI definitions, or suggesting new analytical features.

Please follow the guidelines below to keep contributions organized and consistent.

## 1. Ways to Contribute

You can contribute to this project in several ways:

- **KPI Improvements:** Suggest new retail business KPIs or improve existing KPI definitions, formulas, and calculation logic.
- **Data Quality Checks:** Add or enhance validation rules for completeness, uniqueness, validity, consistency, and freshness.
- **Python Improvements:** Improve the profiling notebook, optimize existing code, or make validation logic more efficient.
- **Excel Workbook:** Improve the KPI dictionary, data dictionary, breakdown tables, or quality contract documentation.
- **Documentation:** Fix errors, improve explanations, and add examples to the README or supporting documentation.
- **Testing:** Identify bugs, test validation rules, and report unexpected results.
- **Feature Suggestions:** Propose meaningful improvements to the project's analytical capabilities.

## 2. Getting Started

To contribute locally:

1. Fork this repository.
2. Clone your fork to your local machine.

```bash
git clone https://github.com/YOUR-USERNAME/KPI-Dictionary-Data-Quality-Contract.git
```

3. Navigate to the project directory.

```bash
cd KPI-Dictionary-Data-Quality-Contract
```

4. Install the required dependencies.

```bash
pip install -r requirements.txt
```

5. Explore the README, data quality contract, KPI dictionary, and profiling notebook before making changes.

## 3. Contribution Workflow

Please follow this workflow when submitting changes:

1. Create a new branch for your contribution.

```bash
git checkout -b feature/your-feature-name
```

2. Make your changes.
3. Test your changes before submitting them.
4. Ensure that existing functionality is not unintentionally broken.
5. Commit your changes with a clear and descriptive message.

```bash
git add .
git commit -m "Add new data quality validation rule"
```

6. Push your branch.

```bash
git push origin feature/your-feature-name
```

7. Open a Pull Request against the original repository's `main` branch.

## 4. Guidelines for Data Quality Contributions

Since data quality is a core part of this project, please follow these principles when adding or modifying validation checks:

- Clearly describe the purpose of each validation rule.
- Specify the relevant data quality dimension.
- Define the expected threshold or validation condition.
- Assign an appropriate severity level: PASS, WARN, or FAIL.
- Include meaningful failure messages wherever applicable.
- Ensure that the check produces consistent and reproducible results.
- Test new validation rules using both clean and deliberately corrupted data where applicable.

Avoid introducing arbitrary thresholds without documenting their assumptions.

## 5. Guidelines for KPI Contributions

When proposing a new KPI or modifying an existing one, provide:

- KPI name and business purpose.
- Calculation formula.
- Unit of measurement.
- Data granularity.
- Required columns and filters.
- Business owner.
- Recommended refresh frequency.
- Any assumptions or known limitations.

New KPIs should have a clear business use case and should not duplicate existing metrics unnecessarily.

## 6. Code and Documentation Standards

Please maintain the following standards:

- Use descriptive variable and function names.
- Follow consistent Python formatting and indentation.
- Add comments where the logic may not be immediately clear.
- Keep documentation accurate and easy to understand.
- Avoid unnecessary dependencies.
- Do not commit temporary files, environment folders, or unrelated datasets.
- Do not upload personal, confidential, or sensitive information.

## 7. Reporting Issues

If you encounter a bug or unexpected result:

1. Check whether the issue has already been reported.
2. Open a GitHub Issue with a descriptive title.
3. Explain the problem and the steps required to reproduce it.
4. Include the expected and actual behavior.
5. Share relevant error messages or screenshots when appropriate.

For data quality issues, mention the affected validation rule and the relevant data quality dimension.

## 8. Pull Request Guidelines

Before submitting a Pull Request, make sure that:

- Your changes have been tested.
- Existing KPI calculations remain correct.
- New or modified data quality checks behave as expected.
- Documentation has been updated where necessary.
- No unrelated files or temporary outputs have been included.

Please provide a clear description of what you changed and why the contribution is useful.

Pull Requests may be reviewed before being merged.

## 9. Important Notes

- Contributions should support the project's focus on retail KPI definitions and data quality monitoring.
- Changes to validation thresholds should include a clear explanation.
- Do not modify the original dataset without documenting the reason.
- The deliberately corrupted dataset should retain its purpose as a test dataset for validating the detection framework.
- All contributions should respect the project's MIT License and the original dataset's applicable usage terms.

## 10. Questions and Suggestions

If you have questions, discover an issue, or have an idea for improving the project, feel free to open a GitHub Issue or start a discussion.

Thank you for helping improve this project!

Every meaningful contribution is appreciated.
