<div align="center">

# Orange Egypt Customer & Network Analytics

### Who stays, who leaves, and what the network does to both.

**A five-page Power BI-style dashboard on a synthetic telecom dataset: 8,000 customers, six months of usage, recharges, complaints, churn and network quality.**

</div>

<p align="center">
  <img src="assets/01-executive-overview.png" alt="Executive Overview page with active customers, active monthly revenue, recharge value and satisfaction cards, a monthly recharge chart, plan mix and churn by region" width="92%" />
</p>

<p align="center">
  <a href="https://momahmoud02.github.io/orange/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Synthetic data, as noted below.</sub>
</p>

---

## About the project

This portfolio project turns a telecom workbook into five connected pages: the customer base and revenue, who churns and why, how the network performs, and how recharges and support tickets behave.

The dashboard has three filters (Region, Segment, Plan) with Reset. Clicking a bar, slice or cell filters the rest of the page, and the filter stays when you change page. Each page uses four different chart types.

> **Data note:** The dataset is **synthetic**. The workbook's own README states that it was built for portfolio practice. It is not Orange data and the figures are not real Orange figures. The dashboard sidebar carries the same label.

> **Trademark note:** Company names and logos belong to their owners. They appear here only to give a personal portfolio sample a recognisable context. There is no affiliation with or endorsement by the company.

## Report at a glance

| | |
| :--- | :--- |
| **Report pages** | 5 |
| **Filters** | Region, Segment, Plan, with Reset and click-to-filter |
| **Period** | March to August 2026 (customers joined 2022 to 2026) |
| **Source sheets** | Customers, Subscriptions, MonthlyUsage, NetworkPerformance, CustomerComplaints, RechargeTransactions, ChurnEvents |
| **Records** | 8,000 customers, 48,000 usage rows, 12,000 tickets, 35,000 recharges, 795 churn events, 84 towers |
| **Data type** | Synthetic |

## What the dashboard shows

| Page | Question it answers |
| :--- | :--- |
| **Executive Overview** | How big is the active base, what does it bring in monthly, and how satisfied is it? |
| **Revenue & Subscriptions** | Which segments and plans carry revenue, and how is it spread per customer? |
| **Customers & Churn** | How many left, when, why, and in which region and segment? |
| **Network & Service Quality** | How do speed, latency, packet loss and dropped calls look by region and technology? |
| **Recharge & Complaints** | How reliable are recharges, and what do customers raise in tickets? |

## Key numbers from the data

| Metric | Value |
| :--- | :--- |
| Customers | 8,000, of which 7,205 are active (90.1%) |
| Active monthly revenue | EGP 986.3 K (91.0% of total monthly revenue) |
| Successful recharge value | EGP 2.10 M, recharge success rate 97.1% |
| Churn | 795 customers (9.9%), EGP 160.6 K of monthly revenue |
| Churn by region | Delta highest at 11.9%, Alexandria 11.2%, Red Sea 11.1% |
| Top churn reason | Poor Network (260 of 795), then Price Competitiveness (155) |
| Average tenure at churn | 25.9 months |
| Support tickets | 12,000, 83.3% resolved, average resolution 9.9 hours |
| Average satisfaction | 3.49 out of 5 |
| Top ticket categories | Slow Internet (3,289), Network Coverage (3,109), Dropped Calls (2,158) |
| Network (August 2026) | 35.5 Mbps average download, 65.2 ms latency, 0.98% packet loss, 4,267 dropped calls |

What stands out in this synthetic data: network-related reasons lead both churn and tickets, so network quality and retention move together in this dataset. Churn is spread fairly evenly across regions, between roughly 9% and 12%.

## Method

1. **Profile the workbook.** Seven sheets were checked for blanks, duplicates and orphan IDs. There were none, and the 795 churn events match the 795 churned customers.
2. **Build a clean model.** Subscriptions were merged into the customer table, dates and types were unified, and a date table was added. No source value was changed.
3. **Flag, do not fix, date issues.** Some usage, complaint and recharge rows fall before the customer's join date, and 68 churn dates fall before join date. These are marked with data-quality columns and left as supplied.
4. **Respect each table's scope.** Network data covers August 2026 only, so Segment and Plan do not affect that page. Revenue over time is shown through recharge value, because the source has no revenue by month.
5. **Use month-over-month.** With six months of data there is no year-over-year comparison, so change badges compare August with July.
6. **Verify.** Dashboard values were compared with independent calculations from the workbook, with and without a Giza and Youth filter.

## Pages

| Executive Overview | Revenue & Subscriptions |
| :---: | :---: |
| ![Executive Overview](assets/01-executive-overview.png) | ![Revenue and Subscriptions](assets/02-revenue-subscriptions.png) |

| Customers & Churn | Network & Service Quality |
| :---: | :---: |
| ![Customers and Churn](assets/03-customers-churn.png) | ![Network and Service Quality](assets/04-network-service-quality.png) |

| Recharge & Complaints |
| :---: |
| ![Recharge and Complaints](assets/05-recharge-complaints.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`assets/`](assets/) | Screenshots of the five pages. |
| `README.md` | This file. |

---

## الملخص بالعربي

داشبورد بشكل Power BI على داتا اتصالات **تجريبية** (مش بيانات أورانج الحقيقية)، من مارس لأغسطس 2026.

- **٥ صفحات:** نظرة عامة، الإيرادات والاشتراكات، العملاء والـ Churn، جودة الشبكة، الشحن والشكاوى.
- **٣ فلاتر:** المنطقة، الشريحة، الباقة، والضغط على أي عمود بيفلتر باقي الصفحة.
- **أهم الأرقام:** 8,000 عميل منهم 7,205 نشط، إيراد شهري نشط 986.3 ألف جنيه، نسبة Churn 9.9% (795 عميل)، ورضا العملاء 3.49 من 5.
- **الملاحظة الأهم:** أكتر سبب للـ Churn وللشكاوى مرتبط بالشبكة، يعني جودة الشبكة والاحتفاظ بالعملاء ماشيين مع بعض في الداتا دي.
- **ملاحظة جودة داتا:** فيه تواريخ في الملف الأصلي قبل تاريخ انضمام العميل. علّمتها وسبتها زي ما هي من غير تعديل.

الداتا تجريبية للتدريب، ومفيش أي ارتباط بالشركة.
