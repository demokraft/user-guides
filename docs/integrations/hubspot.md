---
title: "HubSpot Integration"
description: "Sync lead intelligence from AI Hub into HubSpot contacts and timeline events automatically."
---

## What syncs

When you connect demoKraft AI to HubSpot, every completed AI Demo Agent session automatically creates or updates a contact record in HubSpot with:

- Contact name, email, and company (from the session)
- Qualification score (`dk_qualification_score`)
- Content watched (list of video titles and watch percentages)
- Questions asked to the AI agent
- Session date and duration
- CTA outcome (meeting booked, trial started, or no action)
- A **Timeline Event** on the contact record showing the full session summary

---

## Setting up the HubSpot integration

### Step 1 — Connect your HubSpot account

1. Go to **Settings → Integrations → HubSpot**.
2. Click **Connect HubSpot**.
3. You will be redirected to HubSpot's OAuth screen. Sign in and click **Allow access**.
4. You are returned to demoKraft AI. The connection is confirmed.

> You must be a HubSpot **Admin** or have CRM integration permissions to complete this step.

### Step 2 — Configure contact matching

Choose how demoKraft AI identifies existing HubSpot contacts:

| Method | How it works |
|---|---|
| **Email match** (recommended) | Matches the visitor's email to an existing contact; creates a new contact if no match is found |
| **Email match, no create** | Only updates existing contacts; does not create new ones |

Set your preferred method and click **Save**.

### Step 3 — Configure CRM property sync

By default, the following custom properties are created in HubSpot automatically on first sync:

| HubSpot property | Value |
|---|---|
| `dk_qualification_score` | Number (0–100) |
| `dk_last_session_date` | Date |
| `dk_content_watched` | Multi-line text |
| `dk_questions_asked` | Multi-line text |
| `dk_session_outcome` | Single select (Meeting booked / Trial started / No action) |

You can see these properties in **HubSpot → Contacts → Contact properties → DemoKraft AI**.

### Step 4 — Configure score threshold alerts

Optionally, configure HubSpot workflows to trigger when `dk_qualification_score` reaches a threshold:

1. In HubSpot, go to **Automation → Workflows**.
2. Create a contact-based workflow with the trigger: _"DemoKraft Qualification Score is greater than 75"_.
3. Add actions: assign to a sales rep, enrol in a sequence, send an internal notification email.

---

## Viewing session data in HubSpot

On any contact record, click **Timeline** to see the demoKraft AI session event. The event includes:
- Session name and date
- Qualification score
- Summary of content watched
- Questions asked
- CTA outcome

Click **View full session** to open the complete Lead Intelligence profile in demoKraft AI.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Sessions not appearing in HubSpot | Check that the visitor's email was captured in the session. Anonymous sessions without an email are not synced unless Zapier is used |
| Duplicate contact created | Enable email deduplication in HubSpot (Settings → Data Management → Duplicates) |
| "Insufficient permissions" error during setup | Ensure your HubSpot user has Super Admin or custom CRM integration permissions |
| Custom properties missing | Disconnect and reconnect the integration — properties are created on first sync |

For persistent issues, contact [support@demokraft.ai](mailto:support@demokraft.ai) with your HubSpot portal ID.
