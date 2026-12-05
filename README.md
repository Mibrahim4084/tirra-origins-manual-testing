# Tirra Origins – Manual Testing Project

Manual functional, UI, and form validation testing for the **Tirra Origins** e-commerce and B2B spice-export web application.

## Project Overview

- **Application Under Test:** Tirra Origins Web App
- **Role:** Manual QA Tester
- **Test Environment:** Google Chrome, Windows 11
- **Tools Used:** Google Sheets, Microsoft Excel, Google Drive (defect screenshots)
- **In-Scope:** Storefront, User Accounts, Cart & Checkout, Navigation, Forms
- **Out-of-Scope:** API Testing, Load/Performance Testing, Automation

## Test Execution Summary

| Metric | Count |
| :--- | :--- |
| **Total Modules Tested** | 14 |
| **Total Test Cases** | 110 |
| **Passed** | 71 (64.5%) |
| **Failed** | 39 (35.5%) |
| **Modules with 100% Pass Rate** | 6 (34/34 cases) |
| **Unique Defects Logged** | 36 |

## Module-Wise Test Coverage

| Module | Test Cases | Module | Test Cases |
| :--- | :---: | :--- | :---: |
| Home Page | 20 | My Account | 6 |
| Create Account | 12 | Contact Us | 6 |
| Navigation | 10 | Check Out | 5 |
| Careers | 10 | Exports | 5 |
| Blogs Page | 9 | Events Page | 5 |
| Cart Page | 7 | In-Person Pickup | 4 |
| About Us | 7 | Login | 4 |

## Key Defects Identified

- **Navigation Blockers:** Home menu, Search icon, and User Account icon fail to respond or redirect.
- **Form Validation Gaps:** Subscribe, Learn More, Partnership, and Checkout forms accept invalid inputs (numeric names, malformed emails, alphabetic phone numbers) without displaying error messages.
- **Account & Session Issues:** Edit Profile allows saving empty mandatory name fields; cart items persist unexpectedly after logout.
- **UI & Layout Glitches:** Overlapping input field labels, unnecessary horizontal scrollbar on the Home Page, and Testimonials section stuck in a continuous loading state.

## Testing Approach & Traceability

- **Test Design:** Positive, negative, functional, and UI test cases written module-by-module using standard invalid datasets for form validation.
- **Traceability:** Every failed test case maps directly to its defect entry and visual proof (`Test ID: TO_HP_TC_01` → `Bug ID: TO_HP_01` → Screenshot).
- **Root-Cause Consolidation:** 39 failed test executions were grouped by root cause into 36 unique defects to avoid duplicate reporting.

## Repository Contents

- `Tirra_Origins_Manual_Testing.xlsx` — Complete test cases and bug report workbook 

## Author

**Muhammed Ibrahim**  
[GitHub](https://github.com/Mibrahim4084) • [LinkedIn](https://www.linkedin.com/in/muhammedibrahimqa)
