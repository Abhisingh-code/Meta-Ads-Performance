# 📣 Meta Ad Performance Analysis | Power BI

I compared **Facebook and Instagram** campaigns to see which platform attracted clicks and which recorded more purchases per click.

### 📊 Project Overview

- **48 campaigns** across **4 ad formats**
- **339,812 impressions** | **40,079 clicks** | **2,031 purchases**
- **11.76%** Facebook click-through rate | **11.86%** Instagram click-through rate

### 🛠️ Tools & Skills

**Power BI | DAX | Data Modeling | Campaign Analysis | Data Visualization**

### 🔧 Key Work Performed

- **Data preparation** — Matched each event to its ad, platform and campaign.
- **KPI development** — Used DAX to divide total clicks by impressions and purchases by clicks for each selection.
- **Dashboard design** — Added campaign, demographic and time filters to compare audiences and ad formats.
- **Funnel analysis** — Facebook recorded **5.21 purchases per 100 clicks**, compared with **4.82** on Instagram.

### 📌 Dashboard Pages

- [**Facebook performance**](Dashboard-Screenshots/dashboard.jpg)
- **Instagram performance**

### 📂 Project Files

- [`Datasets/`](Datasets/) — Campaigns and aggregated event counts
- [`Dashboard-Screenshots/`](Dashboard-Screenshots/) — Dashboard preview

### 💡 Platform Comparison

| Platform | Impressions | Clicks | Purchases | Click-through rate | Purchases per click |
|---|---:|---:|---:|---:|---:|
| Facebook | 215,972 | 25,389 | 1,323 | 11.76% | 5.21% |
| Instagram | 123,840 | 14,690 | 708 | 11.86% | 4.82% |

Instagram led on click-through rate by **0.10 percentage points**. Facebook led on purchases per click by **0.39 percentage points**. Comparing the same creative and audience on each platform would help isolate the effect of platform choice.

<details>
<summary>View dashboard preview</summary>

![Facebook performance dashboard](Dashboard-Screenshots/dashboard.jpg)

</details>

<details>
<summary>Reproduce the comparison in Power BI</summary>

Import [segment totals](Datasets/events_by_segment.csv) and [campaigns](Datasets/campaigns.csv) into Power BI Desktop. Relate campaigns to the segment table on campaign_id (one to many). Use platform and ad type as matrix rows. These measures calculate ratios from totals so filters retain the right denominator.

```dax
CTR = DIVIDE(SUM(events_by_segment[Click]), SUM(events_by_segment[Impression]))
Purchases per click = DIVIDE(SUM(events_by_segment[Purchase]), SUM(events_by_segment[Click]))
```

Format both measures as percentages. The export aggregates events after joining each ad to its platform and format. It omits user identifiers and profiles, so the original demographic filters are visible only in the preview. Event counts cannot establish individual attribution or incremental sales.

</details>

### 👤 Author

**Abhishek Singh Janawa**

🔗 [**GitHub Repository**](https://github.com/Abhisingh-code/Meta-Ads-Performance) · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-janawa-6b717415a/)
