# Budget Tracker

A self-hosted personal budgeting app that turns screenshots of my card activity into a month-by-month budget, with projections, plain-language insights and weekly reports.

![Overview page with month-to-date spending, projection, money left and estimated savings](screenshots/01-overview.png)
*The Overview for December: spent so far, projected month-end, money left per day and estimated savings, plus how income splits into recurring bills, spending and savings (names replaced).*

## Overview

I wanted a budget that tells me where I stand today, not a spreadsheet I fill in at the end of the month. Budget Tracker reads the purchases from screenshots of my card apps (sent through a Telegram bot and read with OCR), files every charge under a category by its merchant, and measures each category against a monthly budget. The budgets are my own average spending, so "On track" means a normal month for me.

Every page answers a practical question: am I on pace this month, which category is the problem, what changed since last month, how much can I spend today, and can I trust the numbers. It is a single-user app; because it holds my real finances, every amount and percentage in these screenshots is hidden (shown as `$•••`), the chart shapes and calendar colors are made-up samples, and merchant names, card names and card numbers have been replaced.

This repository holds the documentation, pictures and sample files. The source code is not included.

## Architecture

```mermaid
flowchart LR
  shots["Card-app screenshots"] -->|"Telegram bot"| ocr["OCR reader<br/>pending / posted"]
  ocr --> dup["Duplicate check"]
  dup --> classify["Classify by merchant<br/>rules + my mappings"]
  classify --> review["Review queue<br/>unknown merchants"]
  classify --> db[("Charges<br/>SQLite")]
  db --> budget["Budget model<br/>7 categories, 28-day pace"]
  budget --> pages["Server-rendered pages<br/>overview, projection, trust"]
```

*Screenshots become categorized charges, each measured against a monthly budget built from my own average spending, with coverage warnings so a month with missing screenshots is not mistaken for a frugal one.*

## Walkthrough

### Overview: the month at a glance

*Pictured at the top of this page.*

The top banner states the verdict in one sentence ("On pace to finish over budget"). The four cards below show the projection behind it: the 28-day spending pace, what is left per day for the rest of the month, and how overspending cuts into the planned savings.

![Needs attention and Going well insight lists](screenshots/02-overview-insights.png)
*Insight cards written in plain language: which categories are over budget and by how much, what is on track, and which large one-off charges were counted once. Each one links to the category behind it (names replaced, amounts hidden).*

The app writes these insights itself from the data: overspending categories, large one-off charges that are counted once rather than projected forward, categories under their usual pace, habit-goal streaks and gaps in screenshot coverage.

![Recurring bills, spending by card and budget status bars](screenshots/03-overview-cards-and-status.png)
*Further down: recurring bills taken off the top (with a flag when a charge differs from its set amount), spending per card with a reminder when a card's last screenshot is old, and a pace bar per category (names replaced).*

### Budget: categories against their budgets

![Budget page for December with KPIs and the category table](screenshots/04-budget-month.png)
*The Budget page for the current month. Categories are sorted by urgency; each row shows budget, spent, left, what an even pace would allow by today, the projection, last month by the same day and the usual month.*

![Month pace chart of cumulative spending against the budget](screenshots/05-budget-month-pace-chart.png)
*Month pace: cumulative spending (solid), the projection (dashed), the even pace to budget and a usual month. Above the dotted line means spending faster than the budget allows.*

### Drilling into a category

![Groceries drill-down with KPIs, what stands out and the monthly history chart](screenshots/07-category-drilldown-groceries.png)
*Clicking Groceries opens its own page: this month against budget, the projection, last month by the same day, the usual month, and six months of history with the projected rest of December drawn as a dashed box.*

![Groceries places, largest charges and this month's charges](screenshots/08-category-drilldown-places-charges.png)
*Lower on the same page: the places behind the category (store numbers grouped together), the largest charges of the last 90 days and every charge this month, with pending ones marked (names replaced).*

### Trends

![Trends page with period picker, KPIs and monthly spending by group](screenshots/09-trends.png)
*Trends compares any period with the one before it: preset ranges or a custom date range, the per-day and per-month rate, estimated savings rate, discretionary share and a stacked monthly chart by category.*

![How often times how much table](screenshots/10-trends-how-often-how-much.png)
*"How often × how much" splits each category into purchases per week and average purchase, and estimates what buying less often would save per month.*

### Recurring bills

![Recurring page with rent, electric and phone](screenshots/12-recurring.png)
*Known monthly bills are taken off the top. When one appears on a card it is matched by its card text, filed under Recurring and not counted again as spending; a differing amount is flagged (names replaced).*

### Goals and habits

![Habit goals with weekly bar charts](screenshots/13-goals-habits.png)
*Weekly habit goals about how often I buy, not how much: dining out, no-spend days, fast food and coffee, weekend eating out, online shopping days and small grocery top-ups. Each shows this week's count, the streak and the last eight weeks.*

### Reports: month-end reviews and locked weeks

![Reports page with month-end reviews and the live week](screenshots/14-reports.png)
*Reports lists every month with its result and estimated savings rate, and the current week as a live budget. Weekly budgets are monthly × 12 ÷ 52, and a surplus or overspend rolls into the next week of the same month.*

![November 2026 month review](screenshots/15-month-review.png)
*A month review explains the month: what changed against the previous month and which categories drove it, then a scorecard, top places and a data check (names replaced).*

![Locked weekly report with Export XLSX](screenshots/16-weekly-report-locked.png)
*Each week locks automatically when it ends. A locked report shows budget against actual per group and can be exported to Excel (see Outputs).*

### Transactions

### Dashboards

![Can I spend today dashboard](screenshots/19-can-i-spend-today.png)
*"Can I spend today?" splits what is left of each category's monthly budget evenly over the remaining days. The big number is what is left of today's share, and "The math" table shows exactly how it was calculated.*

![Places dashboard](screenshots/22-places.png)
*Places groups store numbers and order ids into one place per merchant, sortable by money, visits or recency, and compares the last 30 days with the 30 before (names replaced).*

![Data health checks](screenshots/23-data-health.png)
*Data health answers "can I trust the numbers?": the Telegram bot is running, the review queue is empty and there is enough disk space, while an old last screenshot, coverage gaps, old pending charges and flagged charges are listed as things to check (names replaced).*

### Classification

New merchants that the built-in rules (about 164 patterns) do not recognise go to the Review queue; the choice made there is remembered as a mapping.

## Outputs

Each locked week can be exported as an Excel workbook from its report page ("Export XLSX").

![Rendering of the weekly XLSX export](reports/week-2026-12-07-xlsx.png)
*The layout of the weekly export: a Summary sheet (weekly budget, actual, surplus or deficit, rolling in and out per group), a Charts sheet with one doughnut chart per group, and a Categories sheet. Amounts are hidden and the doughnuts are placeholders.*

The export contains only budget groups and amounts, no merchants or card details.

## How it works

- **Capture:** I send screenshots of my card apps to a Telegram bot. The purchases are read with OCR and marked pending or posted. A charge that looks like one already tracked (the same charge read slightly differently from two screenshots) is flagged as a possible duplicate instead of being counted twice silently.
- **Classification:** each charge is matched by merchant text against built-in recognition rules and my own merchant mappings. Unknown merchants wait in Review; payments and transfers are recorded but never counted as spending; known bills are matched to the Recurring list.
- **Budget model:** a monthly plan split into seven spending categories, recurring bills and savings lines. Projections use the last 28 days' pace and leave single charges of $150 or more out of the forward projection. Weekly budgets are derived from the monthly ones and roll over within the month.
- **Trust:** the data health page and the coverage warnings on Overview show when screenshots are missing, so a low month is not mistaken for a frugal one.
- **Hosting:** the app runs on a separate machine outside the Proxmox cluster and is reached privately over Tailscale. It is a server-rendered Python web app; pages are plain HTML and CSS with inline SVG charts.

## Tech stack

- Python 3, server-rendered HTML/CSS, inline SVG charts
- OCR pipeline for card-app screenshots, fed by a Telegram bot running as a systemd service
- Excel (XLSX) export with native charts for weekly reports
- Private access over Tailscale
