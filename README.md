# Retail Performance Dashboard (Power BI)

An interactive Power BI report for a **VP of Sales**, built with UX/UI principles and the **Guided Analytics Framework** (Overview first → zoom and filter → details on demand).

Built for *Applied Power BI Development* (COMP 2456) at BCIT. It was selected by my instructor as the top project in the class.

![Overview](screenshots/01-overview.png)

---

## The business questions

The report was designed around the questions a VP of Sales asked in a stakeholder interview:

- Are we hitting our monthly order targets?
- Where does our revenue and profit come from?
- Which products are being returned most?
- Who are our most valuable customers?

## Report structure

| Page | Purpose |
|---|---|
| **Overview** | Scorecard with 5 sections (Sales, Profit, Productivity, Inventory, Customers), KPIs vs last year and a dynamic Key Insights sentence |
| **Sales** | Revenue trend vs last year and revenue by country |
| **Profit** | Rolling profit, margin by category, profit by category and subcategory |
| **Productivity** | Monthly orders vs target, daily orders by weekday, average order value |
| **Inventory** | Units sold, returns by month, share of returns, returns by product |
| **Customers** | Customer growth, Priority vs Standard spend, customers by occupation |
| **Product Detail** | Drill-through page: right-click any product on Inventory to see its sales and returns |
| **Transactions** | Order-level table used to check that every total matches |

## Key insights (January–June 2017)

- **Revenue grew 211%** vs the same period last year, but order targets were met in **only 1 of 6 months**.
- **Average order value dropped 55%** after accessories and clothing were added in mid-2016. Customers now buy more, cheaper items per order.
- **Accessories have the highest margin (63%) but cause 66% of all returns.**
- **Priority customers spend 1.8x more** than Standard customers ($1,568 vs $862) but make up only 1.8% of customers.

## Screenshots

| Profit | Productivity |
|---|---|
| ![Profit](screenshots/03-profit.png) | ![Productivity](screenshots/04-productivity.png) |

| Inventory | Product Detail (drill-through) |
|---|---|
| ![Inventory](screenshots/05-inventory.png) | ![Product Detail](screenshots/07-product-detail.png) |

| Sales | Customers |
|---|---|
| ![Sales](screenshots/02-sales.png) | ![Customers](screenshots/06-customers.png) |

![Transactions](screenshots/08-transactions.png)

## Design process

1. **Stakeholder interview** with a VP of Sales persona
2. **User persona** and **dashboard strategy** (goals, KPIs, decisions)
3. **Wireframes** for every page before building
4. **Build** in Power BI with a custom theme (consistent colours, fonts, 1280×720 pages, max 4 dropdown slicers)
5. **Test**: every page checked against the Transactions page totals

## Skills and features

- **DAX:** 25+ measures, including year-over-year (`SAMEPERIODLASTYEAR`), rolling 90-day profit, target attainment, share of returns and a dynamic text measure for Key Insights
- **Data modelling:** dimensional model with two fact tables (Sales, Returns) sharing Calendar, Products and Territories dimensions; the product dimension is snowflaked into category and subcategory lookups
- **Report design:** KPI cards with conditional ▲/▼ colours, page navigator, zoom buttons, synced slicers, drill-through, custom theme
- **AI-assisted development:** AI was used as an assistant for layout, DAX and summaries. Every output was checked and recorded in the AI log.

## Files

| File | Description |
|---|---|
| `Retail_Performance_Dashboard.pbix` | The Power BI report (open with Power BI Desktop) |
| [Wireframes](Retail%20Performance%20Report%20Wireframes.pdf) | Mock-ups of every page |
| [Stakeholder brief](Stakeholder_brief.pdf) | 1-page summary for the VP of Sales |
| [User persona](UserPersona.pdf) | VP of Sales persona |
| [Dashboard strategy](Dashboard_Strategy_Adventure_Works.pdf) | Goals, KPIs and decisions |
| [AI output log](AI_Output_log.pdf) | Every AI-generated output and my evaluation of it |

## Data

Adventure Works sample retail data (January 2015 – June 2017). Inventory and productivity use proxies (units sold, returns, orders per day), because the dataset has no stock or salesperson data.

## Author

**Melody Doru** · Data Analysis student, BCIT · [LinkedIn](https://www.linkedin.com/in/melody-doru/)
