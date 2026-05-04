# IT3040 - ITPM Assignment 1 (Option 2)

## Functional and Usability Testing of PixelsSuite Website

This project contains the Playwright automation test created for the IT3040 ITPM Assignment 1.

Website Tested:
https://www.pixelssuite.com/

Automated Feature:
- Image Format Conversion (Convert to PNG)

## Prerequisites

Make sure the following are installed:

- Python 3.11 or above
- Google Chrome browser
- Playwright

## Installation Steps

Open Command Prompt or VS Code Terminal and run:

```bash
pip install playwright openpyxl
```

Install Playwright browsers:

```bash
python -m playwright install
```

## Running the Test

Run the following command:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

## Expected Result

After successful execution:

- Preview should be detected
- PASS status should appear in terminal
- execution_results.csv should contain one record
- Screenshot should be saved in the results folder

## Project Files

- image_preview_test.py
- execution_results.csv
- sample.png
- results/preview_pass.png

## Author

Name: Lindhiya S  
Module: IT3040 – ITPM  
Assignment: Assignment 1 – Option 2