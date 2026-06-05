---
title: "Calendly Integration"
description: "Add a meeting booking CTA inside AI Hub sessions so prospects can book directly while watching a demo."
---

## What the Calendly integration does

The Calendly integration embeds a meeting booking call-to-action directly inside AI Demo Agent sessions. When a visitor reaches a high-interest moment or reaches the end of the demo, they can book a meeting without leaving the Hub experience.

Bookings are logged in demoKraft AI's Lead Intelligence report and synced to HubSpot or Salesforce automatically.

---

## Setting up the Calendly integration

### Step 1 — Connect Calendly

1. Go to **Settings → Integrations → Calendly**.
2. Click **Connect Calendly**.
3. Sign in to your Calendly account and grant access.
4. You are returned to demoKraft AI. Your Calendly event types are now available.

### Step 2 — Configure the booking CTA

1. Open your AI Hub session and go to **Session Settings → CTA**.
2. Under **Primary CTA**, select **Book a Meeting (Calendly)**.
3. Choose the **Calendly event type** to use (e.g. 30-Minute Discovery Call, 15-Minute Intro).
4. Configure the CTA button:
   - **Button text** — e.g. _"Book a 30-minute call"_ or _"Talk to Sales"_
   - **Button placement** — End of session only / After qualifying questions / Floating button (always visible)
5. Save the settings.

### Step 3 — Test the booking flow

1. Click **Preview Session** to run through the demo as a visitor.
2. Click the CTA button to test the booking flow.
3. Verify that a test booking appears in your Calendly calendar and in the demoKraft AI Lead Intelligence panel.

---

## Where the booking CTA appears

| Placement | When it shows |
|---|---|
| **End of session** | After the last content item plays |
| **After qualifying questions** | Immediately after the AI agent collects qualifying answers |
| **Floating button** | Visible at all times in the session player |
| **Triggered by agent** | The AI agent proactively offers booking after a specified number of content items |

For AI Demo Agent Guided Sessions, we recommend the **Triggered by agent** option. Configure the agent to say: _"It sounds like demoKraft AI could be a strong fit for your team. Would you like to speak with one of our team members? I can show you available times right now."_

---

## Booking data in Lead Intelligence

When a visitor books a meeting via Calendly in a Hub session:

- The booking is logged in the visitor's Lead Intelligence profile under **CTA Outcome: Meeting Booked**
- Meeting date, time, and Calendly event type are recorded
- The booking syncs to HubSpot or Salesforce as a scheduled meeting on the contact record
- A Slack alert is sent if the Slack integration is active

Your sales team sees the prospect's full Hub engagement profile before the meeting — features watched, questions asked, and qualification score — so the first call starts from a position of insight.

---

## Using multiple Calendly event types

You can configure different Calendly event types for different sessions:

- **Top-of-funnel demo sessions** → 15-minute discovery call
- **Mid-funnel evaluation sessions** → 45-minute technical demo
- **Enterprise sessions** → Custom enterprise conversation

Go to each session's **CTA settings** and select the appropriate event type.

---

## Calendly link without the Calendly integration

If you prefer not to connect via OAuth, you can also add a Calendly CTA using a direct link:

1. Copy your Calendly booking link from your Calendly account.
2. In Session Settings → CTA, select **External Link** as the CTA type.
3. Paste your Calendly link as the destination URL.
4. The link opens Calendly in a new tab. Bookings are not automatically tracked in demoKraft AI — only the click event is recorded.

For full booking tracking and CRM sync, the OAuth connection is recommended.
