# Yoga Buddy · Studio workflows

[Open the prototype](https://lanfanghai.github.io/yoga-buddy-mockups/) · [Start a sample pass sale](https://lanfanghai.github.io/yoga-buddy-mockups/fig_2_4_record_pass_sale.html)

This HTML, CSS and JavaScript prototype explores a studio rule. Staff need a valid date of birth to quote an age-based price and a payment confirmation to issue a pass.

## Try the age boundary

1. Open **Record a pass sale**, search for `0148` and select the matching sample customer.
2. Leave the four-class pass selected. The customer turns 62 on the sample sale date, November 21, 2026. The price should be **$60** instead of the standard $70.
3. Try issuing the pass without confirming payment. The sale should remain unconfirmed. Confirm payment and try again to see the four initial credits.

| Sample ID | Case | Expected behavior |
|---|---|---|
| 0148 | Exactly 62 on the sale date | The senior rate applies. |
| 0000 | Missing birth date | The prototype cannot quote a price. |
| 0001 | Birth date after the sale date | The sale stops before payment. |

## Screens

The [registration](fig_2_3_register_customer.html) and [pass sale](fig_2_4_record_pass_sale.html) screens use sample data in browser session storage. Use fictional names and dates. No payment is processed. The [schedule](fig_2_5_schedule.html), [sales report](fig_2_6_sales_report.html) and [attendance report](fig_2_7_attendance_report.html) are design mockups.

To inspect the prototype locally, run `python3 -m http.server 8000` in the repository root and open [the local page](http://localhost:8000/).
