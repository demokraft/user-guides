---
title: "Zapier Integration"
description: "Connect demoKraft AI to 5,000+ apps — trigger any workflow when a Hub session completes."
---

## What the Zapier integration does

The Zapier integration lets you connect demoKraft AI to any app in Zapier's library of 5,000+ integrations. Use it to:

- Add leads to a marketing email sequence in Mailchimp or Brevo when they complete a demo
- Create tasks in Asana or Monday.com when a hot lead finishes a session
- Add contacts to a Google Sheet for manual review
- Send a personalised follow-up email via Gmail or Outlook
- Post a custom message to any Slack channel
- Create a deal in Pipedrive or another CRM not natively supported

---

## Setting up the Zapier integration

### Step 1 — Get your demoKraft API key

1. Go to **Settings → Integrations → Zapier**.
2. Click **Generate API Key**.
3. Copy the API key — you will need it in Zapier.

### Step 2 — Connect in Zapier

1. Log in to [zapier.com](https://zapier.com).
2. Click **Create Zap**.
3. Search for **demoKraft AI** as the Trigger app.
4. Select your trigger event (see available triggers below).
5. When prompted, enter your demoKraft AI API key to authenticate.

### Step 3 — Configure your trigger

**Available triggers:**

| Trigger | When it fires |
|---|---|
| **Session Completed** | Any visitor completes a Hub session |
| **Hot Lead Completed Session** | A session completes with a qualification score above your threshold |
| **Meeting Booked** | A visitor books a Calendly meeting during a session |
| **Trial Started** | A visitor starts a free trial from a session CTA |
| **New Lead Identified** | A new visitor's email is captured for the first time |

### Step 4 — Map the data fields

demoKraft AI passes the following fields from each trigger event to Zapier:

| Field | Example value |
|---|---|
| `visitor_email` | sarah@acmecorp.com |
| `visitor_name` | Sarah Chen |
| `visitor_company` | Acme Corp |
| `qualification_score` | 87 |
| `session_name` | Q3 2026 Product Demo |
| `session_date` | 2026-06-05T09:32:00Z |
| `content_watched` | Product Demo (94%), CRM Integration (78%) |
| `questions_asked` | Does this work with Salesforce Enterprise? |
| `cta_outcome` | meeting_booked |
| `meeting_date` | 2026-06-07T10:00:00Z |
| `lead_intelligence_url` | https://app.demokraft.ai/leads/abc123 |

Map these fields to the appropriate fields in your Zap's action app.

---

## Example Zaps

### Add demo completions to a Brevo email sequence

**Trigger:** Session Completed (score ≥ 50)
**Action:** Brevo → Add Contact to List → _"Demo Completions — Nurture"_
**Fields:** `visitor_email`, `visitor_name`, `visitor_company`, `qualification_score`

### Create a Monday.com task for hot leads

**Trigger:** Hot Lead Completed Session
**Action:** Monday.com → Create Item in _"Hot Leads Board"_
**Fields:** Item name = `visitor_name` + `visitor_company`, Score column = `qualification_score`, Notes = `questions_asked`

### Send a personalised follow-up email via Gmail

**Trigger:** Session Completed
**Action:** Gmail → Send Email
**To:** `visitor_email`
**Subject:** _"Your demoKraft AI demo summary"_
**Body:** Include `content_watched`, `questions_asked`, and a link to book a call

### Add to Google Sheets pipeline tracker

**Trigger:** Hot Lead Completed Session
**Action:** Google Sheets → Add Row
**Columns:** Date, Name, Email, Company, Score, Questions, CTA Outcome

---

## Zapier vs native integrations

| | Native HubSpot/Salesforce | Zapier |
|---|---|---|
| Setup time | 5 minutes | 15–30 minutes per Zap |
| Data depth | Full Lead Intelligence profile | Configurable per Zap |
| Two-way sync | Yes (for CRM updates) | One-way (demoKraft → app) |
| Best for | CRM-centric sales teams | Custom multi-app workflows |

Use native integrations for your primary CRM and Zapier for additional tools and custom workflows.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Zap not triggering | Check that the API key is correct in Zapier. Re-authenticate if needed |
| Missing fields in Zap data | Ensure the session captured the visitor's email. Sessions without email have limited data |
| Zap runs but no data in target app | Check field mapping in the Zap — required fields in the target app may not be mapped |
| Rate limit errors | Zapier free plans have task limits. Upgrade your Zapier plan if you are processing high session volumes |

Contact [support@demokraft.ai](mailto:support@demokraft.ai) for Zapier-specific integration issues.
