---
title: "Integrations Overview"
description: "Connect demoKraft AI to your CRM, calendar, Slack, and 5,000+ apps via Zapier."
---

## Overview

demoKraft AI integrates with the tools your sales, marketing, and customer success teams already use. Lead intelligence from AI Hub flows automatically into your pipeline — no manual data entry, no copy-paste.

---

## Native integrations

These integrations are built directly into demoKraft AI and are configured in **Settings → Integrations**.

| Integration | What syncs | Setup guide |
|---|---|---|
| **HubSpot** | Lead profiles, qualification scores, session data → HubSpot contacts and timeline events | [HubSpot](hubspot) |
| **Salesforce** | Lead profiles, qualification scores, session data → Salesforce Leads, Contacts, and Activities | [Salesforce](salesforce) |
| **Slack** | Real-time alerts for hot leads, session completions, and meeting bookings | [Slack](slack) |
| **Calendly** | Meeting booking CTA in AI Hub sessions; bookings sync to CRM automatically | [Calendly](calendly) |
| **Zapier** | Connect to 5,000+ apps — trigger any workflow when a Hub session completes | [Zapier](zapier) |

---

## Setting up an integration

1. Go to **Settings → Integrations**.
2. Find the integration you want to connect.
3. Click **Connect** and follow the authentication flow (OAuth for HubSpot, Salesforce, and Slack; API key for Zapier and Calendly).
4. Configure the sync settings specific to that integration.
5. Click **Save**. The integration is now active.

---

## How data flows

When a visitor completes an AI Demo Agent Guided Session:

1. demoKraft AI generates a Lead Intelligence profile (see [Lead Intelligence](../ai-hub/lead-intelligence))
2. The profile is pushed to your connected CRM (HubSpot or Salesforce) as a new or updated contact
3. A Slack notification is sent to your configured channel if the qualification score exceeds your threshold
4. If a Calendly meeting is booked in the session, it appears in the sales rep's calendar immediately
5. If Zapier is configured, any connected workflow (e.g. adding to a marketing sequence, creating a Jira ticket, sending a follow-up email) is triggered automatically

---

## Custom integrations

For integrations not available natively or through Zapier, demoKraft AI offers a **Webhook** option:

1. Go to **Settings → Integrations → Webhooks**.
2. Click **Add Webhook**.
3. Enter your endpoint URL.
4. Select the events to send (session completed, meeting booked, lead score threshold crossed).
5. Choose the payload format (JSON).

The webhook payload includes the full Lead Intelligence profile in a structured JSON format. Use this to build custom integrations with your internal tools, data warehouse, or CRM.

Webhook documentation and the full JSON schema are available in **Settings → Integrations → Webhooks → View Schema**.

---

## Enterprise integrations

Enterprise plan customers can request custom integration support, including:
- Pre-built Salesforce managed package
- Custom HubSpot workflow templates
- SFTP data export (for data warehouse ingestion)
- Dedicated integration support

Contact [support@demokraft.ai](mailto:support@demokraft.ai) to discuss Enterprise integration requirements.
