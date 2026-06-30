# Superstore Sales & Profit Dashboard

## Overview
An Excel dashboard built on the Sample Superstore dataset (a well-known
US retail dataset covering Furniture, Office Supplies, and Technology
orders across four regions). Built to practice pivot tables, charts,
slicers, and — most importantly — asking the right business questions
before touching any data.

## Tools Used
Microsoft Excel — Pivot Tables, PivotCharts, Scatter Charts, Slicers

## Questions Asked
1. Which regions and categories actually drive profit — not just sales?
2. Does discounting hurt profit, and if so, at what point?

## What the Dashboard Shows

**Profit by Region**
West is the strongest-performing region by a clear margin, with Central
the weakest. This raises a natural follow-up question for a future
iteration: is Central underperforming due to lower sales volume, or
lower margins on similar volume?

**Profit by Category**
Technology and Office Supplies drive almost all profit. Furniture
contributes comparatively little — worth investigating further, since
low Furniture profit could be a sales volume issue, a margin issue, or
a discounting issue specific to that category.

**Discount vs Profit (scatter chart)**
Plotting every order's discount against its profit shows a clear
pattern: profit is healthiest at low or no discount, and starts turning
consistently negative once discount crosses roughly 30%. It's not a
sharp cutoff — more of a tipping zone — but the pattern is visible and
consistent across hundreds of orders.

**Interactive Slicer**
A Region slicer controls both the Region and Category pivot charts
together, so clicking a region updates both views at once. (The
scatter chart is built directly from raw data rather than a pivot
table, so it isn't connected to the slicer — a known limitation of
mixing pivot-based and raw-data-based charts in one dashboard.)

## What I Learned
The biggest lesson wasn't a tool, it was sequencing: decide what
questions you're actually trying to answer *before* cleaning or
charting anything, otherwise you end up cleaning columns that don't
even matter for your analysis. I also learned that slicers only
control the specific pivot table they're inserted from by default —
connecting multiple pivot tables to one slicer requires Report
Connections, which isn't obvious until you've hit the problem yourself
(my two charts didn't move together until I made that connection).
Finally, I learned that not every chart needs a pivot table — the
scatter chart for discount vs. profit works directly off raw rows,
which was a new pattern for me.

## Files
- `Sample-Superstore-Dashboard.xlsx` — full workbook with raw data,
  pivot tables, and the assembled dashboard
- `README.md` — this file
