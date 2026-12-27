# Call Centre Dashboard

An interactive Excel dashboard that tracks call volume, sales and customer satisfaction for a team of five call centre representatives.

![Call centre dashboard showing totals, calls by month and weekday, and results by representative](dashboard.png)

## Key findings

The data covers **1,000 calls** from January to December 2023.

- **Overall:** $96,623 in purchases, 89,850 minutes on calls and an average rating of 3.9 out of 5.
- **Busiest months:** March (155 calls) and April (136), with a second peak in October (114).
- **Quietest month:** August, with 50 calls.
- **Busiest day:** Saturday (161 calls). Thursday is the quietest (128).
- **Representatives:** R02 handled the most calls (218), but R03 brought in the most sales ($20,872 from 207 calls).
- **Happy callers:** 307 calls had a rating that rounds to 5.

## How it works

Pick a representative in the **Rep** filter and the dashboard updates:

- The small number on each card shows that representative's result next to the overall total.
- The month and weekday charts show only their calls.
- Their bar is highlighted in the representative charts, so they are easy to compare with the team.

![The same dashboard filtered to representative R03](dashboard-filtered.png)

## Excel skills used

- **Data model and DAX:** measures for calls, sales, minutes, average rating and 5-star calls
- **PivotTables and slicer:** one filter connected to several PivotTables
- **Formulas:** `IF`, `IFS`, `TEXT`, `ROUND` and `NA`, with structured table references
- **Charts:** combined line and area chart, plus bar charts with dynamic highlighting
- **Dashboard design:** cards linked to live cells

Example DAX measure:

```dax
5* Rating = CALCULATE([Call Counts], calls[Rating rounded] = 5)
```

## What's in the workbook

| Sheet | Contents |
| --- | --- |
| Dashboard | The interactive dashboard |
| Pivots | PivotTables and helper cells behind the charts |
| Data | Call records and customer details |
| Assets | Icons used on the cards |

## How to open it

Download [Call-Centre-Dashboard.xlsx](Call-Centre-Dashboard.xlsx) and open it in a recent desktop version of Excel for Windows. If Excel shows Protected View, click **Enable Editing** to use the filter.

## Credits

I built this while following [Chandoo's](https://chandoo.org) Excel course. The sample data and project idea come from that course.

## Author

**Ghulam Raza**, Data Analyst · [GitHub](https://github.com/razaparvi) · [LinkedIn](https://www.linkedin.com/in/ghulam-raza-71ba11200)
