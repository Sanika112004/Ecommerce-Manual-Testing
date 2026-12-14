# E-Commerce Website Manual Testing – SauceDemo

**Tester:** Sanika Bhostekar  
**Type:** Manual functional testing  
**Application:** https://www.saucedemo.com/

## Objective
Validate the core e-commerce shopping journey and record outcomes using structured test cases, bug reports, and an execution report.

## Tools
Google Chrome, Microsoft Excel, Microsoft Word, Git and GitHub.

## Scope
Login, inventory display, cart operations, checkout information, checkout overview, order completion, and logout.

## Project structure
- `01_Test_Plan/` – test plan document
- `02_Test_Cases/` – test cases and execution notes
- `03_Bug_Reports/` – defect report template
- `04_Test_Evidence/Screenshots/` – add screenshots captured during execution
- `05_Test_Execution/` – execution summary and log

## Results already reported by tester
- Valid login: Pass
- Inventory names, images, prices and controls: Pass
- Add to cart: Pass
- Remove from cart: Pass
- Checkout information and overview: Pass
- Item name, quantity, item price, tax and total: Pass
- Finish order / confirmation: Pass

Invalid-password login and logout are marked **Not Run** because their results have not been provided. Execute them before publishing a final dated report.

## How to use
1. Open `02_Test_Cases/Test_Cases.xlsx`.
2. Execute each test on the demo site.
3. Update Actual Result and Status only after observing behavior.
4. For a reproducible failure, add a row to `03_Bug_Reports/Bug_Report.xlsx` and save a screenshot in `04_Test_Evidence/Screenshots/`.
5. Maintain the execution log and update results after re-testing.

## Important
Use demo credentials and dummy checkout information only. Do not include real personal data, passwords, or payment details. Do not claim defects that you have not reproduced.
