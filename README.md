# Sensitive Data Detection & Privacy Protection Tool

## Project Overview

This project is a Python-based tool designed to detect sensitive information in text data, mask detected values, and assess potential privacy risks. It supports both synthetic datasets and uploaded TXT or CSV files.

## Objectives

- Identify sensitive information in text.
- Detect email addresses, phone numbers, CNICs, IP addresses, and URLs.
- Mask detected sensitive values to improve data privacy.
- Generate summary reports and risk assessments.
- Validate detection and masking functionality through test cases.

## Features

- Synthetic dataset generation (400 records).
- Regex-based sensitive data detection.
- Automated data masking.
- Category-wise detection summaries.
- Basic privacy risk assessment.
- TXT and CSV file upload and analysis.
- CSV report generation.
- Data visualization.
- Detection and masking validation tests.

## Technologies Used

- Python
- Pandas
- Regular Expressions (Regex)
- Matplotlib
- Google Colab

## Project Results
| --- | --- |
- Total records analyzed: 400
- Records containing sensitive data: 350
- Sensitive values detected: 600
- Records masked: 350
- Unchanged records: 50
- Detection validation: 7 passed
- Masking validation: 6 passed

## Risk Assessment

The project uses a simple rule-based approach:

- **Low:** No sensitive values detected.
- **Medium:** One sensitive type detected.
- **High:** Two or more sensitive types detected.

These categories are project-level indicators, not results of a professional security audit.

## Generated Reports

The project generates CSV reports for:

- Sample sensitive data
- Detected sensitive data
- Masked data
- Privacy summary
- Risk assessment
- Uploaded masked report
- Detection validation results
- Masking validation results

## Visualizations

Three graphs are generated:

- Detection by category
- Risk distribution
- Masking results

## How to Run

1. Open the `.ipynb` notebook in Google Colab.
2. Run the notebook cells in sequence.
3. Generate and analyze the synthetic dataset.
4. Optionally upload a TXT or CSV file for analysis.
5. Review the generated reports and visualizations.

## Limitations

- Evaluated only on synthetic data generated in the same formats the patterns target, so the 100% detection rate is expected by design,  not a measure of real-world accuracy.
- Phone numbers are matched only in the 03XXXXXXXXX format (not +92 or dashed forms); CNICs only with dashes.
- URLs are matched only when they start with http:// or https://.
- Some valid-looking IP addresses (for example version numbers like 1.2.3.4) are masked as false positives.
 
 ## Privacy Note

The repository uses synthetic sample data for demonstration. Do not upload real personal or confidential information to a public repository.

Safe Report: The uploaded file analysis generates a privacy-safe CSV report (uploaded_masked_report.csv). It excludes the original unmasked text and contains only masked text, detected data types, detection counts, record IDs, and file names. This helps prevent the exposure of original sensitive information in exported reports

