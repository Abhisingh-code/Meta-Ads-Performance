# Meta Ads performance | Facebook and Instagram

Which platform generated more purchases per click? I built a Power BI dashboard to compare four ad formats across campaigns, audience segments and time periods.

![Facebook report page](dashboard.jpg)

| Platform | Impressions | Clicks | Purchases | Click-through rate | Purchases per click |
|---|---:|---:|---:|---:|---:|
| Facebook | 215,972 | 25,389 | 1,323 | 11.76% | 5.21% |
| Instagram | 123,840 | 14,690 | 708 | 11.86% | 4.82% |

Instagram had a slightly higher click-through rate. Facebook recorded 0.39 percentage points more purchases per 100 clicks. A useful next test would compare the same creative and audience on both platforms before shifting spend.

## Reproduce the comparison

Import [segment totals](events_by_segment.csv) and [campaigns](campaigns.csv) into Power BI Desktop. Relate campaigns to the segment table on campaign_id (one to many). Use platform and ad type as matrix rows. These measures calculate ratios from totals so filters retain the right denominator.

```dax
CTR = DIVIDE(SUM(events_by_segment[Click]), SUM(events_by_segment[Impression]))
Purchases per click = DIVIDE(SUM(events_by_segment[Purchase]), SUM(events_by_segment[Click]))
```

Format both measures as percentages. The export aggregates events after joining each ad to its platform and format. It omits user identifiers and profiles, so the original demographic filters are visible only in the preview. Event counts cannot establish individual attribution or incremental sales.
