---
title: "Slack Integration"
description: "Receive real-time alerts in Slack when hot leads complete a demo session or book a meeting."
---

## What the Slack integration does

The Slack integration delivers instant notifications to your sales team when high-intent events occur in AI Hub:

- A visitor completes a demo session above your qualification score threshold
- A visitor books a meeting via Calendly during a session
- A visitor starts a free trial from a Hub session
- A specific company (by domain) views your content

Alerts arrive in the Slack channel of your choice with a summary of the visitor's profile and a direct link to their full Lead Intelligence report.

---

## Setting up the Slack integration

### Step 1 — Connect Slack

1. Go to **Settings → Integrations → Slack**.
2. Click **Connect Slack**.
3. You will be redirected to Slack's OAuth screen. Select your workspace and click **Allow**.
4. You are returned to demoKraft AI. The connection is confirmed.

### Step 2 — Choose your notification channel

1. In the Slack integration settings, click **Select Channel**.
2. Choose the Slack channel where alerts should be posted (e.g. `#sales-alerts`, `#hot-leads`).
3. Click **Save**.

> Ensure the demoKraft AI bot is invited to private channels before selecting them. In Slack, open the channel and type `/invite @demoKraft AI`.

### Step 3 — Configure alert triggers

Click **Configure Alerts** and set:

| Alert | Condition | Default |
|---|---|---|
| Hot lead completed session | Qualification score ≥ threshold | Score ≥ 75 |
| Meeting booked | Any Calendly booking from a Hub session | On |
| Trial started | Any trial signup from a Hub session | On |
| Company alert | Specific domain viewed content | Off (configure domains) |
| Session completed | Any completed session | Off |

Adjust the Hot lead threshold to match your sales team's definition of a priority lead.

---

## What an alert looks like

When a hot lead alert fires, Slack displays a card like this:

```
🔥 Hot Lead — demoKraft AI Hub

Visitor: Sarah Chen (sarah@acmecorp.com)
Company: Acme Corp
Score: 87/100
Watched: Product Demo (94%), CRM Integration (78%)
Asked: "Does this work with Salesforce Enterprise?"
Outcome: Meeting booked — Jun 7, 2026 at 10:00am

→ View full profile
→ Open in HubSpot
```

The card includes direct links to the Lead Intelligence profile in demoKraft AI and to the contact record in your connected CRM.

---

## Per-session Slack alerts

In addition to workspace-level alerts, you can configure Slack notifications on a per-session basis:

1. Open any AI Hub session.
2. Go to **Session Settings → Notifications**.
3. Choose a different Slack channel (or the same one) for alerts from this specific session.
4. Adjust the score threshold for this session independently.

This is useful for account-based campaigns — you can route alerts for a specific account's demo directly to the AE responsible for that account.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Bot not posting in channel | Invite the bot to the channel: `/invite @demoKraft AI` |
| "Channel not found" error | Ensure the selected channel still exists. If it was deleted, select a new channel in settings |
| Not receiving alerts for sessions | Check that the visitor's qualification score exceeded your configured threshold |
| Bot was removed from workspace | Reconnect the integration via **Settings → Integrations → Slack → Reconnect** |
