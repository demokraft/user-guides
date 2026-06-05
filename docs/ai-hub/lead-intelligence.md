---
title: "Lead Intelligence"
description: "The structured engagement profile your sales team receives before every first conversation."
---

## What is Lead Intelligence?

Lead Intelligence is the data profile demoKraft AI generates for every visitor who completes an AI Demo Agent Guided Session. By the time your sales team contacts a prospect, they already know:

- Which content the prospect watched, skipped, and re-watched
- What qualifying questions they answered and how
- What questions they asked the AI agent
- How long they spent on each section
- Their overall engagement and qualification score
- Whether they completed a CTA action (booked a meeting, started a trial)

This eliminates the "cold first call" — your reps start every conversation with context.

---

## The Lead Intelligence profile

Each session generates a structured profile with the following sections:

### Visitor Identity
- Email address (if provided during qualification or CTA action)
- Name (if provided)
- Company (detected from email domain, or entered by the visitor)
- IP-based location (city, country)
- Device and browser

> **Anonymous visitors:** If a visitor does not provide their email, they are tracked by session ID. If they later provide their email (e.g. by booking a meeting via Calendly), the session data is merged with their profile automatically.

### Qualification Data
- Answers to each qualifying question (from the AI Demo Agent)
- Qualification score (0–100), calculated from:
  - Intent indicators in their answers ("purchasing within 30 days" vs "just browsing")
  - Engagement depth (content watched, questions asked, session duration)
  - CTA completion (meeting booked, trial started)

### Content Engagement
For each content item in the session:

| Metric | What it means |
|---|---|
| **Watched** | Percentage of the video watched |
| **Re-watched** | Segments the visitor rewound and watched again |
| **Skipped** | Segments the visitor fast-forwarded past |
| **Time spent** | Total seconds on this content item |
| **Engagement score** | Combined depth-of-watch indicator |

### Questions Asked
The full log of questions the visitor asked the AI agent, with the agent's responses. This is one of the most valuable signals for sales reps — it reveals exactly what the prospect is thinking and what they need to hear to move forward.

### Session Timeline
A chronological view of every action the visitor took during the session: opened session, watched video 1 (0:00–2:34), asked a question, re-watched segment, booked a meeting, etc.

### Outcome
- Meeting booked (with Calendly link to the booking)
- Trial started
- External link clicked
- Session abandoned (with the last action before leaving)

---

## Accessing Lead Intelligence profiles

### In AI Hub
1. Go to **AI Hub → Sessions**.
2. Click on any session to see the full visitor list.
3. Click on any visitor to open their Lead Intelligence profile.

### In your CRM
If you have connected HubSpot or Salesforce, each Lead Intelligence profile syncs as a contact record with all session data in a custom properties section.

- **HubSpot:** Session data appears as a timeline event on the contact record and as custom properties prefixed `dk_` (e.g. `dk_qualification_score`, `dk_content_watched`, `dk_questions_asked`).
- **Salesforce:** Session data appears as an Activity record linked to the Lead or Contact, with custom fields in the DemoKraft section.

See [HubSpot Integration](../integrations/hubspot) and [Salesforce Integration](../integrations/salesforce) for setup instructions.

### Via Slack notification
When a high-intent session completes (qualification score above your configured threshold), you can receive an instant Slack notification with a summary of the visitor's profile. See [Slack Integration](../integrations/slack).

---

## Qualification score thresholds

Set your own thresholds to define what a qualified lead looks like for your team:

1. Go to **Hub Settings → Lead Scoring**.
2. Configure score bands:

| Band | Score range | Recommended action |
|---|---|---|
| **Hot** | 75–100 | Immediate follow-up — SDR or AE outreach within 24 hours |
| **Warm** | 50–74 | Nurture sequence — enrol in email drip or schedule discovery call |
| **Cool** | 25–49 | Marketing queue — add to newsletter, send relevant case study |
| **Cold** | 0–24 | Low intent — no immediate action required |

3. Configure **Slack or email alerts** for Hot leads so your sales team is notified the moment a high-intent prospect completes a session.

---

## Lead data retention

Lead Intelligence data is retained for:
- **Starter plan:** 90 days
- **Growth plan:** 12 months
- **Enterprise plan:** Custom retention period

Visitor data is processed in accordance with GDPR and PDPA (Singapore). Visitors are shown a data processing notice at the start of each session. You can customise the notice text in **Hub Settings → Privacy**.
