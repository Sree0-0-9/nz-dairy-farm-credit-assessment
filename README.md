# NZ Dairy Farm Credit Assessment and Cash Flow Stress Testing

**Can a 500-cow Canterbury dairy farm cover its annual debt payments and still run short of cash in winter?**

I built a monthly Excel model to separate two questions: how much debt the farm can service over a year, and how much it needs to borrow before milk receipts arrive. The case covers June 2027 to May 2028. All figures are in NZ dollars and describe a hypothetical farm, not a client or a bank's credit decision.

**[Download the Excel model](./NZ_Dairy_Farm_Credit_Assessment_and_Stress_Test.xlsx?raw=true)** | [Compare the six scenarios](#scenario-results)

## What the annual figure misses

In the base case, $660,000 of cash available for debt service covers $404,017 in scheduled payments **1.63 times**. But seasonal borrowing peaks at **$667,408 in August**, leaving only **$32,592** of the $700,000 facility unused. A 20% rise in feed costs alone reduces that buffer to $7,208.

![Base case: borrowing rises from $275,678 in June to $667,408 in August against a $700,000 facility, then falls to zero by January.](./seasonal-borrowing.png)

## Scenario results

| Case | Change from base | Cash DSCR | Peak funding need | Unused facility or (shortfall) |
| --- | --- | ---: | ---: | ---: |
| Base | Original assumptions | 1.63x | $667,408 | $32,592 |
| Milk price | $1 less per kg of milksolids | 1.16x | $669,328 | $30,672 |
| Production | 10% less milk | 1.21x | $669,136 | $30,864 |
| Feed cost | 20% higher feed costs | 1.45x | $692,792 | $7,208 |
| Interest | Both borrowing rates up 2 percentage points | 1.41x | $683,872 | $16,128 |
| Combined | All four changes plus a 20% fall in property value | **0.51x** | **$712,755** | **($12,755)** |

Cash debt service coverage ratio (DSCR) divides cash available after tax, drawings and maintenance capital expenditure by term principal and interest on both facilities. Peak funding need is measured before applying the facility limit. Figures are rounded from the saved assumptions.

## Credit assessment

The largest single pressure on seasonal funding is feed cost. The largest single hit to annual coverage comes from the milk price. These call for different checks: I would review the timing of feed purchases and processor payments for the first, and test another season of lower milk prices for the second.

Under combined stress the farm reaches the facility limit and ends the year with $303,847 of seasonal debt outstanding. The $12,755 peak shortfall is only part of the problem. With annual coverage below 1.0x, a larger seasonal facility alone would not restore repayment capacity.

## Explore the workbook

1. Download the workbook and open it in Excel. Select a case in **Summary!C5**. Try **Base**, then **Feed cost**, then **Combined**.
2. Compare coverage, peak borrowing and the first funding gap on **Summary**. Read **Credit Paper** for the risks and follow-up questions.
3. Trace the monthly milk receipts, costs, debt payments and borrowing in **Forecast**. **Assumptions** uses `MATCH` and `CHOOSE` to select the drivers for the same forecast. `MIN` and `MAX` constrain borrowing and isolate funding gaps.
4. Review **Checks** for reconciliations and **Guide** for the calculation definitions. The table above is a snapshot; the workbook recalculates when you change inputs.

The milk payment schedule and lending terms are illustrative. Opening receivables can soften the first-year cash impact of lower prices, so a longer stress test should carry closing receivables and debt into the next season.
