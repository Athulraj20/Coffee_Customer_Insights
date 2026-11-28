# Coffee Customer Insights

A Power BI portfolio project exploring coffee-shop sentiment by topic and customer retention through purchase behaviour. The report brings together a Costa-themed sentiment page and a Starbucks-themed retention page with reusable animated visuals.

![Coffee Customer Insights overview design prototype](previews/overview.png)

## What’s in the report

| Page | What it shows |
| --- | --- |
| Overview | Navigation to the sentiment and retention pages |
| [Customer Sentiment](previews/customer-sentiment.png) | Costa vs. peers, positive sentiment by brand, review volume by topic, and positive share by topic for both groups |
| [Customer Retention](previews/customer-retention.png) | Customer counts and shares across RFM segments, average days since purchase, orders, spending, and an At-risk segment callout |

## Data and methods

- **Sentiment** uses simulated, theme-based reviews and aspect-based sentiment analysis (ABSA). The UK design example shows **240 mock reviews**, including **65 for Costa** and **175 for peers**.
- **Retention** uses recency, frequency, and monetary value (RFM) to describe customer groups. The design example shows **14,988 customer profiles**. The **At risk** segment comes from the RFM rules. The churn experiments were near chance, with ROC-AUC from **0.496 to 0.508**.
- The PNGs are design prototypes. The values shown in the Power BI report depend on its data and filters.

## Open the project

1. Download [Coffee Customer Insights.pbix](report/Coffee-Customer-Insights.pbix) and open it in Power BI Desktop.
2. Use the report tabs to move between Overview, Sentiment, and Retention.
3. To reuse a custom visual, import its file from [visuals](visuals/) into your report and use **Format visual** to edit the colours, text, or animation.

This is an independent portfolio project. Costa Coffee and Starbucks branding identify the companies featured in the designs.
