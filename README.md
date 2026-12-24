# Meta Ad Performance Analysis

### Dashboard Link

[View both dashboard screenshots](#report-snapshot)

## Problem Statement

Which platform attracted more clicks per impression, and which recorded more purchases per click?

I compared Facebook and Instagram across 48 campaigns using click-through rate and purchases per click.

**Power BI | DAX | Data Modeling | Campaign Analysis | Data Visualization**

### Steps followed

- **Step 1.** Matched each event to its ad, platform and campaign.

- **Step 2.** Used DAX to divide total clicks by impressions and purchases by clicks for each selection.

- **Step 3.** Added campaign, demographic and time filters to compare audiences and ad formats.

**How to check the result**

Check the totals against the **4,284 rows** in the public segment export. Calculate each rate from aggregate counts so smaller segments do not receive extra weight.

<details>
<summary>Reproduce the comparison in Power BI</summary>

Import [segment totals](Datasets/events_by_segment.csv) and [campaigns](Datasets/campaigns.csv) into Power BI Desktop. Relate campaigns to the segment table on campaign_id (one to many). Use platform and ad type as matrix rows. These measures calculate ratios from totals so filters retain the right denominator.

```dax
CTR = DIVIDE(SUM(events_by_segment[Click]), SUM(events_by_segment[Impression]))
Purchases per click = DIVIDE(SUM(events_by_segment[Purchase]), SUM(events_by_segment[Click]))
```

Format both measures as percentages. The export aggregates events after joining each ad to its platform and format. It omits user identifiers and profiles, so the original demographic filters are visible only in the preview. Event counts cannot establish individual attribution or incremental sales.

</details>

## Report Snapshot

### 1. Facebook Ad Performance

![Facebook campaign dashboard showing 216K impressions, an 11.76% click-through rate and engagement trends](Dashboard-Screenshots/01-facebook-ad-performance.webp)

### 2. Instagram Ad Performance

![Instagram campaign dashboard showing 124K impressions, an 11.86% click-through rate and 708 purchases](Dashboard-Screenshots/02-instagram-ad-performance.webp)

## Insights

### [1] Campaign activity

Across **48 campaigns** and **four formats**, the data contains **339,812 impressions**, **40,079 clicks** and **2,031 purchases**.

| Platform | Impressions | Clicks | Purchases | Click-through rate | Purchases per click |
|---|---:|---:|---:|---:|---:|
| Facebook | 215,972 | 25,389 | 1,323 | 11.76% | 5.21% |
| Instagram | 123,840 | 14,690 | 708 | 11.86% | 4.82% |

### [2] Clicks and purchases

Instagram led on click-through rate by **0.10 percentage points**. Facebook led on purchases per click by **0.39 percentage points**. A comparison using the same creative and audience would help isolate the platform effect.

## Project Files

- [`Datasets/`](Datasets/) — Campaigns and aggregated event counts
- [`Dashboard-Screenshots/`](Dashboard-Screenshots/) — Two Power BI dashboard screenshots

### Author

**Abhishek Singh Janawa**

🔗 [**GitHub Repository**](https://github.com/Abhisingh-code/Meta-Ads-Performance) · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-janawa-6b717415a/)
