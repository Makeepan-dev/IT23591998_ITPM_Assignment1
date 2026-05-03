# Test Automation UI - Option 2

This repository contains the automated test script for the `pixelssuite.com` image format conversion feature, as part of the ITPM Project Assignment 1.

## Prerequisites
- Python 3.11 or 3.12 installed on your system.
- Playwright installed on your system.

## Installation Steps
1. Navigate to the project directory in your terminal:
   ```bash
   cd test_automation_ui
   ```
2. Install the required dependencies:
   ```bash
   pip install -U pip
   pip install playwright openpyxl
   playwright install
   ```

## Running the Tests
To execute the automated test script for the image format conversion preview functionality, run the following command from the `test_automation_ui` directory:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

## Results
- The test results will be automatically appended to `execution_results.csv`.
- Screenshots of the test execution (pass/fail) will be saved in the `results` directory.
