---
title: "Analytics"
description: "Measure content engagement, lead intent, and business outcomes across your Hub."
---

## Overview

AI Hub's analytics dashboard transforms passive video metrics into actionable sales intelligence. Rather than just showing view counts, it tracks what matters for B2B pipeline: how deeply prospects engaged with specific features, what they asked the AI, and whether that engagement led to a meeting or a closed deal.

Access Analytics from the **Analytics** tab in AI Hub's left navigation.

---

## Dashboard sections

### Summary metrics

The top of the dashboard shows workspace-level KPIs:

| Metric | What it measures |
|---|---|
| **Total sessions** | Number of unique demo sessions started across all playlists/sessions |
| **Avg. completion rate** | Average percentage of content watched across all sessions |
| **Qualified leads** | Sessions with a qualification score of 50 or above |
| **Hot leads** | Sessions with a qualification score of 75 or above |
| **Meetings booked** | CTA completions via Calendly or other booking integrations |
| **Trials started** | CTA completions via trial signup link |

The summary can be filtered by date range (last 7 days, 30 days, 90 days, or custom).

---

### Content engagement

For each video in your library:

| Metric | Detail |
|---|---|
| **Completion rate** | % of viewers who watched to the end |
| **Average watch time** | Mean seconds watched |
| **Drop-off chart** | Timeline showing exactly where viewers stopped watching |
| **Re-watch segments** | Timeline showing segments that were rewound and re-watched (high-value indicators) |
| **Feature-level engagement** | If chapters are configured, completion rate per chapter |

**How to use drop-off data:**
Drop-off spikes indicate weak points in your content. If viewers consistently stop at the same moment, the content at that point may need revision — the script may be unclear, the demo may be showing something irrelevant to that audience, or the section may be too long.

Re-watch spikes indicate high-interest moments — viewers went back to watch again. These are the features or benefits that resonated most. Lead with them, or feature them more prominently in the demo flow.

---

### Audience intelligence

Aggregate data across all visitors:

| Metric | Detail |
|---|---|
| **Top qualifying answers** | How your visitors describe their role, team size, and intent |
| **Top questions asked** | The questions visitors asked the AI agent most frequently |
| **Visitor companies** | Companies whose employees viewed your content (domain-based) |
| **Geographic distribution** | Countries and cities of your visitors |
| **Device breakdown** | Desktop / Mobile / Tablet split |

> **Top questions asked** is particularly valuable for your sales team. If 40% of visitors ask "Does this integrate with Salesforce?", that question needs to be answered earlier and more prominently in the demo. It also tells your AEs what objections to expect and prepare for.

---

### Lead pipeline

A list view of all lead profiles with filtering and sorting:

| Column | Description |
|---|---|
| Visitor | Name, email, company (where known) |
| Date | When the session occurred |
| Score | Qualification score (0–100) |
| Watched | % of content watched |
| Questions | Number of questions asked |
| CTA | Meeting booked / Trial started / None |
| CRM | Synced to HubSpot / Salesforce (with link) |

Click any row to open the full [Lead Intelligence](lead-intelligence) profile for that visitor.

---

### Business outcomes

Track the downstream revenue impact of your Hub:

| Metric | Detail |
|---|---|
| **Meetings booked from Hub** | Calendly bookings where the prospect first interacted via Hub |
| **Trials started from Hub** | Free trial signups attributed to a Hub session |
| **Deals influenced** | CRM deals where at least one contact had a Hub session (HubSpot/Salesforce integration required) |
| **Revenue influenced** | Sum of deal values for deals in the Deals Influenced list |

Attribution is tracked via UTM parameters and CRM contact matching. Sessions where the visitor's email matches a CRM contact are automatically linked.

---

## Exporting analytics data

1. Click **Export** in the top-right of any analytics section.
2. Choose your format: CSV or Excel.
3. Select the date range.
4. The export downloads immediately.

Exports include all fields visible in the dashboard plus additional raw fields (session IDs, timestamps, IP-based geolocation).

---

## Setting up alerts

Receive notifications when important events occur:

1. Go to **Analytics → Alerts**.
2. Click **New Alert**.
3. Configure the trigger:
   - Qualification score above [threshold]
   - A specific company (by email domain) views content
   - A visitor books a meeting
   - Completion rate on a specific video drops below [threshold]
4. Set the notification method: **Email** or **Slack** (Slack integration must be configured — see [Slack Integration](../integrations/slack)).

> **Tip:** Set a Slack alert for qualification score > 75 and route it to your sales channel. Your SDR team gets a real-time ping every time a high-intent prospect finishes a demo — before the prospect even leaves the page.
