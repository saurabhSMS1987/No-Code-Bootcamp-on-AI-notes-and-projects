# Day 8.9: Julius AI

Revision notes on Julius AI, a companion to Day 8 (AI Tools 1). Written in simple words with real-world examples.

> **Source:** the course's companion page for Julius AI (https://julius-ai.netlify.app/). Prices, limits and figures are **as stated on that page**. Check Julius's own site before you buy.

---

## 1. What is Julius AI? (in one minute)

**Julius is an AI data analyst.** You upload a spreadsheet or connect your data, ask a question in plain English, and it produces a **chart, table, model or report**, showing the steps it took.

**Simple picture:** a smart analyst sitting next to your spreadsheet. It is **not** a replacement for a full dashboard system.

```mermaid
flowchart LR
    A["1. Bring data<br/>CSV, Excel, PDF, images, connectors"] --> B["2. Ask in plain language"]
    B --> C["3. Julius writes and runs<br/>Python, R or SQL"]
    C --> D["4. You inspect chart, assumptions, code<br/>and ask follow-ups"]
    D --> E["5. Turn it into a report, Notebook,<br/>schedule or Slack update"]
```

**Numbers on the page:** 2M+ users, 10M+ visualisations, 40+ chart types.

**Good fit:** teams that work with spreadsheets and CSVs often (marketing, finance, operations, HR, research), small businesses with no analyst, anyone needing quick charts or a data story.
**Poor fit:** governed live dashboards, high-stakes work with no human check, huge warehouse data, code-first data teams, and occasional users.

---

## 2. Your first session

1. Ask for a **data overview**: columns, row counts, missing values, date ranges.
2. **Check totals** against your source.
3. Only then narrow to a **specific decision**.

**Mindset:** it speeds up analysis, but **you still own the interpretation**.

---

## 3. Feature map

| Feature | Plain explanation | Example |
|---|---|---|
| Natural-language analysis | ask questions like you would a colleague | "Which region grew fastest last quarter?" |
| Auto charting | 40+ chart types, such as bar, line, scatter, heatmap, treemap, Sankey, 3D | a sales heatmap by month |
| **Notebooks** | saved multi-step workflows you can rerun on new data | a monthly cash-flow analysis |
| Live connectors | link to Snowflake, BigQuery, PostgreSQL, Google Sheets, Stripe and more | pull fresh sales every morning |
| Custom agents | trained on your business definitions | it knows what "active customer" means for you |
| Data cleaning | tidy messy files | fix mixed date formats |
| Predictive analysis | forecasting, regression, churn | next quarter's revenue estimate |
| Report builder | polished reports | a weekly leadership report |
| Code transparency | shows the code it ran | so an analyst can check it |

**Recent themes on the page:** team features and shared notebooks, live data, MCP support, Slack delivery and scheduling, better reasoning modes on higher plans.

---

## 4. Demo ideas

| Demo | What happens |
|---|---|
| **Messy CSV to quarterly revenue chart** (main demo) | about 30 seconds |
| Sales deal scoring | score 500 deals in a Google Sheet and write results back |
| Executive story | housing prices vs mortgage rates on a two-axis chart, plus a narrative |
| Team question in Slack | ask a data question and get a chart back |
| Notebook template | cash flow, email performance, forecasting or HR analytics on fresh data |
| Scheduled report | a daily marketing report to Slack or email |

**Golden rule after every demo:** ask Julius to show the **calculation steps, the assumptions and three checks** against the original data.

---

## 5. Use by team

| Team | Typical analyses |
|---|---|
| Finance | cash flow, forecasting, variance, budget vs actual, portfolio analysis |
| Marketing | ad performance (Google and Meta), keywords, CRM segments, email results, attribution |
| HR | attrition signals, performance trends, hiring funnel, survey themes |
| Operations and supply chain | inventory turnover, supplier performance, bottlenecks, procurement spend |
| Research and academia | surveys, regression, publication-ready charts, explaining statistics |
| Economics and real estate | housing vs rates, macro trends from CSVs |

*(In class on Day 8, the instructor pointed a student with 150-per-second sensor data towards Julius, since AI analyses data best by running formulas or code, not by reading thousands of rows directly.)*

---

## 6. Prompts (RCTFC)

**Role, Context, Task, Format, Checks.** The Checks line matters most here, because Julius can give **plausible but wrong** analysis.

| Prompt | Purpose |
|---|---|
| First Upload Diagnostic | review data quality only, no strategy yet |
| Messy Spreadsheet Cleaner | clean and **log every change**, no silent row deletion |
| Revenue Trend Story | trends, drivers, outliers, refund and discount checks |
| Marketing Campaign Performance | CPA, ROAS, CTR and budget advice |
| Sales Deal Scoring Model | transparent 0 to 100 score, no invented fields |
| Forecast With Sanity Checks | scenarios, compare with a baseline, **no claims of certainty** |
| Executive Data Report Builder | facts vs interpretation, plus a "Needs Human Review" section |
| PDF Table Extraction Review | rate extraction confidence, convert to CSV or Excel |

**Example (illustrative):** "You are a finance analyst. Using this sales file, show monthly revenue and the three biggest outliers. Explain the steps. List your assumptions. Flag anything you are unsure about."

---

## 7. Plans (as on the page)

| Plan | Price per month | Best for |
|---|---|---|
| Free | $0 | a look at the interface. Basic visuals, limited use, one user |
| Plus | $16 | individuals who need real file analysis and Notebooks |
| Pro | $37 | regular analysts with heavier, repeated work |
| Max | $166 | power users with long, frequent, complex sessions |

- The free tier is a **teaser**: about 15 messages a month, and one real session can use it up.
- Before recommending a paid plan to a company, check refund and cancellation rules, file retention, connector availability and the data policy. The page notes billing complaints on a review site, so verify the terms.

---

## 8. Limits and review rules

- **Hallucination risk** on complex or unclear data.
- **No true live dashboards.** It sends scheduled reports. Use Tableau or Power BI for production dashboards.
- **Slows down** with 100K+ rows or multi-GB files.
- **PDF table extraction** varies in quality.
- **Mandatory human review** for finance, medical, compliance, hiring, legal, investor reporting and operational commitments.

**Verification checklist (with a sample question for each)**

| Check | Ask Julius |
|---|---|
| Totals | "Re-add the total from the raw rows." |
| Definitions | "How did you treat refunds, taxes and duplicates?" |
| Time periods | "Are there gaps or mixed date formats?" |
| Models | "What is the baseline and your confidence?" |
| Charts | "Show the axes and how you grouped the data." |

**Privacy:** the page has no privacy section. It only says to verify the data policy, file retention and governance before adopting.

---

## 9. A 30-day pilot

```mermaid
flowchart LR
    A["Pick ONE function"] --> B["Choose 3 repeat analyses"]
    B --> C["Build a prompt and review library"]
    C --> D["Measure: time saved,<br/>decisions helped, errors caught"]
    D --> E{"Scale?"}
    E -- "yes" --> F["Pro, Teams or Enterprise"]
    E -- "no" --> G["Keep for exploration and drafts"]
```

---

## Key takeaways

1. **Julius = an AI data analyst** for spreadsheets and CSVs: ask, get charts and reports.
2. Begin with a **data overview**, then narrow the question.
3. **Always verify.** Ask for steps, assumptions and checks against the source.
4. Great for exploration and drafts. **Not** a replacement for governed dashboards.
5. The free tier is only a teaser.
6. Start with a **30-day pilot** on three repeat analyses.
