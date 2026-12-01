# Travel Expense Calculator

Calculates business-trip allowances under German tax rules and turns them into a report for your records or your employer. Domestic per diems follow § 9 (4a) EStG: the partial rate for more than 8 hours away and for arrival and departure days, the full rate for days with 24 hours away, and the rule for trips over midnight without an overnight stay. Trips abroad use the country and city rates of the BMF table in force on the travel date, the place reached before midnight and the last place of business abroad, and the BMF fallback rules for countries the table does not list. Meals provided by the employer reduce the per diem, never below zero. Mileage uses the statutory per-kilometre rates for cars and other motor vehicles; the overnight flat rate is applied only for employer reimbursement. Receipts you enter are added at actual cost. You get an itemised breakdown in chat, a PDF report and a CSV for payroll or bookkeeping, and every result names its source and valid-from date. Not covered: public-sector travel law (BRKG and state laws), the three-month rule, receipt scanning and filing with ELSTER or any tax office.

## Install

```
/plugin marketplace add krautdawg/ki-katapult-claude-plugins
/plugin install travel-expenses@ki-katapult
```

## Example prompts

- Calculate my travel expenses: Berlin to Munich, 12–14 Oct, 590 km by car.
- Breakfast was provided by my employer — adjust my per diem.
- Make a travel expense report PDF for these trips.

## Files

Tools that read files take the file content (text, or base64 for binary files) or an HTTPS link to the file. Files attached in the chat are not passed to MCP servers.

## Not professional advice

Results are automated checks and calculations based on the published rules. They are not tax, legal or other professional advice. For decisions about your own case, ask a tax adviser, lawyer or other qualified professional.

## Links

- Website: https://plugins.ki-katapult.de/plugins/travel-expenses
- Privacy: https://plugins.ki-katapult.de/privacy
- Terms: https://plugins.ki-katapult.de/terms
- Support: https://plugins.ki-katapult.de/support
