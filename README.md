# Hosting renewal prices · 14 December 2026

How often did an entry plan's advertised price rise at renewal? In our snapshot, 19 rates went up and nine stayed the same. Two providers did not publish enough information for this calculation.

[Source table and current prices at GetYourWebHost](https://getyourwebhost.com/web-hosting-renewal-prices/) · [Year-by-year cost calculator](https://getyourwebhost.com/tools/true-cost/)

## How to read the CSV

Each row is one entry plan from the dated snapshot. Prices are advertised monthly equivalents before tax. Compare renewal and introductory rates within a row. A blank renewal rate means unknown, not zero. Group amounts by currency. Promotional terms and minimum payments differ.

## Reproduce the result

~~~python
import csv
from statistics import mean, median

with open("prices-2026-12-14.csv", encoding="utf-8") as source:
    rows = list(csv.DictReader(source))
changes = [
    100 * (float(row["renewal"]) / float(row["intro"]) - 1)
    for row in rows if row["renewal"]
]
assert (len(rows), len(changes), changes.count(0)) == (30, 28, 9)
print(round(median(changes), 1), round(mean(changes), 1))
~~~

The median was 154.1% and the unweighted mean was 210.6%. A 154% increase means the new price is 2.54 times the original one.

## Limitations

This is a cross-section of provider offers including shared hosting, managed plans and cloud servers. It cannot measure changes to existing customers' invoices. An unchanged rate does not guarantee a future price. Check contract length, cash due today, renewal interval and required extras before comparing totals.

I run GetYourWebHost. Some hosting providers pay us referral commissions. Those payments do not determine the ordering of the price comparison.
