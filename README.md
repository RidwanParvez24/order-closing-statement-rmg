# 5.8% hidden fabric over-use found across 1,596 closed orders, on one page

### How an Order Closing Statement turned scattered department sheets into one trusted view of every closed order

**Insight Edge Analytics** · Ridwan Parvez, Business Analyst · Data Analyst
*Built with Power BI · SQL · Excel · ERP data*

![Order Closing Statement home page](images/01-home.png)

---

## 1. The result

| | |
|---|---|
| **1,596** | closed orders brought into one statement |
| **~26.5 million pcs** | of garments traced from order to cut to ship |
| **5.8%** | fabric over-use against booking, now visible on page one |
| **~237 tonnes** | of leftover grey and finish fabric found and located |
| **40%** | on-time shipment rate, flagged for the first time as the weakest area |
| **11 pages** | from portfolio overview down to a single job |

---

## 2. Context

The client is a **vertically integrated knit garment (RMG) manufacturer**. Every order passes through its own knitting, dyeing and finishing, cutting, sewing and finishing floors before it ships to international fashion brands.

Each order touches **six or more departments**, and each one keeps its own records in the ERP and in Excel. A single season can close **more than a thousand jobs** across many buyers and styles.

*Client name, buyers, styles and order values are kept confidential.*

---

## 3. The problem

In the owner's words:

> *"When an order is closed, I don't know if we made money on it until weeks later."*

> *"Knitting says one number, the store says another, cutting says a third. Every closing meeting turns into an argument about whose figure is right."*

> *"By the time we see the fabric loss, the next order is already cut the same way."*

What this meant in practice:
- **Slow reports:** order closing was a manual Excel exercise, done long after shipment.
- **Numbers that didn't match:** yarn, grey, finish fabric and garment quantities came from different sheets with different cut-off dates.
- **Late decisions:** process loss above SOP, fabric over-use and leftover stock were found only after the money was gone.
- **No early warning:** nothing told management which buyer, style or stage needed action first.

---

## 4. My approach

I ran this as a business analysis project first and a reporting project second.

| Step | What I did |
|---|---|
| **1. Process mapping** | Mapped the full order flow: yarn issue → knitting → grey store → dyeing and finishing → finish store → cutting → sewing → finishing → ex-factory. Recorded where each quantity is created, moved, lost or left over. |
| **2. Gap analysis** | Compared what management needed to know at closing with what the ERP and Excel files could give. Found missing links: transfers in and out, short bookings, manual adjustments, and fabric sitting in WIP. |
| **3. Requirements** | Agreed the closing KPIs with each department: Order-to-Cut %, Cut-to-Ship %, Order-to-Ship %, yarn / dyeing / cutting / sewing loss against **SOP**, booking vs actual consumption per dozen, leftover by location, and on-time shipment. |
| **4. Solution design** | Designed one data model and a page structure that reads like a closing meeting: *story first, then detail*. Set one rule for color: **red only for real alerts.** |
| **5. Build** | Built the Power BI model with 100+ DAX measures, custom HTML story cards and an 11-page report with drill-down from portfolio to buyer, style and job. |
| **6. UAT** | Checked report totals against department closing sheets with each department, fixed definitions where teams used different rules, and signed off the KPIs before release. |

**Why this matters:** a report builder makes charts from the data they are given. A business analyst first finds out *why* the numbers don't match, fixes the definitions, and only then builds the report.

---

## 5. The solution

An **Order Closing Statement**: one Power BI report that answers *"Did this order go to plan?"* in under a minute.

**Executive Summary: the whole portfolio as one story.**
Five sections read top to bottom like a closing meeting: Garments & Shipment, Fabric Leftover, Fabric Consumption, Process Loss vs SOP, and the Key Story header with what needs action.

![Executive Summary](images/02-executive-summary.png)

**Loss Analysis: where the money is lost.**
Process loss against SOP by buyer and by style, booking vs actual consumption per dozen, leftover fabric by buyer and style, and an **Action List** that ranks styles by how many areas are off target.

![Loss Analysis (buyer and style names blurred)](images/03-loss-analysis.png)

**Management View: one status, one alert list.**
A single **Portfolio Status** (Excellent / Watch / Critical), the closing metrics in production-flow order, and plain-language key alerts with an owner for each.

![Management View](images/04-management-view.png)

**Also included:** Job-Wise Report, Textile, Garments, Fabric Consumption, RMG Performance, Trims & Accessories, and a Closed Jobs list. Every page shares one set of filters: fiscal year, month, buyer, season, style and job.

---

## 6. Results

**Shipment: on target**
- Order-to-Cut: **97.6%**
- Cut-to-Ship: **101.9%**
- Order-to-Ship: **99.4%** against a 100% target
- Leftover garments: **0%**

**Process loss: within SOP in 3 of 4 stages**

| Stage | Actual | SOP | Status |
|---|---|---|---|
| Yarn loss | 0.4% | 1.0% | Within SOP |
| Dyeing loss | 12.1% | 13.0% | Within SOP |
| Sewing reject | 0.6% | 1.8% | Within SOP |
| Excess cut | −2.4% | 3.6% allowance | **Short cut**: needs review |

**Fabric: the hidden cost**
- Actual consumption **4.80 kg/dzn** against **4.54 kg/dzn** booked: **+5.8% over-use**, about **564 tonnes** more fabric than booked.
- **~237 tonnes** of leftover fabric located: grey 50%, finish 50%, split between WIP and store and ready for reuse or sale.

**Delivery: the weakest link**
- **40% on-time shipment.** 60% of jobs shipped late, now assigned to Planning & Commercial with a clear owner.

**What changed for management**
- **One version of the truth:** every department reads the same closing numbers.
- **Alerts, not spreadsheets:** red appears only where action is needed.
- **2 of 5 areas** (excess cut and fabric consumption) are flagged automatically on the home page.

---

## 7. Lesson

> **Most reporting problems are process problems.**

The numbers didn't match because each department measured at a different point in the process, not because the data was wrong. Map the process and agree one definition per KPI *before* you build the dashboard. The dashboard then becomes the easy part, and the arguments in the closing meeting stop.

---

## 8. Free 30-minute report review

**Do your order closing numbers arrive late, or not match between departments?**

Book a **free 30-minute report review**. I'll look at how you close orders today and show you where the gaps are, in production, fabric or shipment. You'll get a clear next step, whether you work with me or not.

**Insight Edge Analytics**
*I analyse your business, then build the solution, proven with data.*
Ridwan Parvez · Business Analyst · Data Analyst
**[Add your email / WhatsApp / LinkedIn / booking link here]**

---

## What's in this repo

```
order-closing-statement-rmg/
├── README.md                         ← this case study
├── images/                           ← report screenshots (client names, logo and values hidden)
├── powerbi/
│   ├── dax/kpi-measures.dax          ← 130 KPI measures (shipment, yarn, dyeing, cutting, sewing, leftover, delivery)
│   ├── dax/html-story-measures.dax   ← 33 HTML/DAX "story card" measures
│   └── theme/InsightEdge_Theme.json  ← Power BI theme in Insight Edge brand colors
└── docs/
    ├── data-model.md                 ← tables, columns and relationships
    └── report-pages.md               ← what each of the 11 pages answers
```

**Not included, on purpose:** client data, source SQL and connection details, row-level security setup, and client logos. This repo shows the method and the logic, not the client's data.

### Use the theme
Power BI Desktop → **View → Themes → Browse for themes** → choose `powerbi/theme/InsightEdge_Theme.json`.

### Use the DAX
Each measure in `powerbi/dax/` is written as `MEASURE 'Name' = …`. Paste the expression into a new measure in Power BI, then map the column names to your own fact table.
