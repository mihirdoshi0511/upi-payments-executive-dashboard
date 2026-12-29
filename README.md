# PayPulse: UPI Payments Executive Dashboard (Power BI)

**Mihir Doshi** | Data Analyst | Independent portfolio project

> All data is synthetic. PayPulse, its banks and merchants are fictional. This is not employer or client work. Built with AI assistance.

## Business question
In Q1 2026 (January to March), how healthy was payment success, why did payments fail, when was the platform under most stress, and what should the business do next?

## Headline results

| KPI | Q1 2026 |
|---|---|
| Transactions | 100,000 |
| Successful payments | 94,975 |
| Success rate | 94.98% |
| Total payment value (successful) | ₹14.01 Cr |
| Average ticket | ₹1,475 |
| Average processing time | 1,186 ms |
| Failed | 3,915 (3.91%) |
| Pending + reversed | 1,110 |

March against February: transactions up 18.9% and payment value up 18.3%.

## Dashboard pages

| Page | What it answers |
|---|---|
| CEO Cockpit | Is payment health on track? |
| Growth and Customers | Where do volume and value come from? |
| Peak Load and Reliability | When is the platform under stress? |
| Failures, Banks and Risk | What should be fixed first? |
| Transaction Details | Which individual payments are behind a number? |

<img width="6150" height="3525" alt="UPI_Dashboard_v2_pages-to-jpg-0001" src="https://github.com/user-attachments/assets/d8864adb-6576-46d0-af1c-3931176b5592" />
<img width="6150" height="3525" alt="UPI_Dashboard_v2_pages-to-jpg-0002" src="https://github.com/user-attachments/assets/8731916e-93db-49b0-86f4-32ddbc80dd2d" />
<img width="6150" height="3525" alt="UPI_Dashboard_v2_pages-to-jpg-0003" src="https://github.com/user-attachments/assets/3f2efb38-ae4f-44d3-85e4-f781b4a362ea" />
<img width="6150" height="3525" alt="UPI_Dashboard_v2_pages-to-jpg-0004" src="https://github.com/user-attachments/assets/ad8699c0-38d1-4e32-a2bb-0aab2d7dd8a0" />
<img width="6150" height="3525" alt="UPI_Dashboard_v2_pages-to-jpg-0005" src="https://github.com/user-attachments/assets/b33d8eba-4af0-4e2f-95c6-1e338b6eaeea" />

## Key insights

| Finding | Evidence | Suggested action (owner) |
|---|---|---|
| Peak hours are weaker | Success 93.94% vs 95.61% off-peak; processing 1,498 ms vs 994 ms | Add capacity before peaks (Engineering) |
| Cashback days strain the platform | Success 91.43% vs 95.16% on normal days | Load-test before campaigns (Engineering, Product) |
| One bank lags most | Fernhill Co-operative Bank at 89.81% | Agree an improvement target (Bank Relations) |
| One app release underperforms | Version 3.2.1 at 91.89% | Investigate and prompt upgrades (Product, Engineering) |
| Slow networks struggle | 3G/2G at 88.50% | Test a lighter payment flow (Product) |
| Technical Decline is the top reason | 1,290 payments | Review declines weekly (Operations) |

Peak hours are 12:00 to 13:59 and 19:00 to 21:59. The findings show where results differ, not proven causes. The Action Plan "payments at stake" figures are upper-limit estimates that overlap, so they should not be added together.

## Data preparation
Cleaning is done in Excel and Power Query:

- Removed 15 rows with zero or negative amounts.
- Trimmed and upper-cased status values, so trailing spaces no longer count successful payments as failures.
- Trimmed bank names and set blank states to `Unknown`.
- Kept app version as text, not a date.
- Added peak-hour flag and status group (Success, Failed, Exception).

## Tools and skills
Power BI Desktop, DAX, Power Query (M), Excel, data cleaning, KPI design, dashboard design.

## Repository structure

```
upi-payments-dashboard/
  README.md
  dashboard/  UPI_Dashboard_CEO.pbix
  data/       UPI_Transactions_Q1_2026_clean_1.xlsx
  scripts/    PowerQuery_fix.txt
  scripts/    UPI_CEO_v2_DAX.docx
  images/     six page screenshots
```

## How to open
1. Download the repository and open the `.pbix` file in a recent version of Power BI Desktop.
2. To refresh the data, go to **Home > Transform data > Advanced Editor** and change the file path on the `Source =` line to where the Excel file is saved.
3. Click **Close & Apply**.
