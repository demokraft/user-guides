---
title: "Sharing Modes"
description: "Three deployment modes for your content — choose the right format for every use case."
---

## Overview

AI Hub offers three ways to share and deploy your content. Each mode provides a different balance between interactivity, lead qualification depth, and viewer experience. Choose the mode that matches your use case and audience.

---

## Mode 1 — Static Playlist

A sequential playlist of videos and docs that viewers watch at their own pace. No AI agent interaction. Works like a structured video library or course.

**Best for:**
- Customer onboarding sequences
- Employee training modules
- Internal knowledge bases
- Product documentation portals

**How it works:**
1. In AI Hub, click **New Playlist** → **Static Playlist**.
2. Add content items from your library in your desired order.
3. Configure a title, description, and thumbnail.
4. Set [access control](access-control) (Open, Credential-Based, or Whitelisted).
5. Publish and share the link.

Viewers see a structured list of videos. They can watch in order or jump to any item. Completion is tracked in [Analytics](analytics).

**Analytics available:**
- Per-video completion rates
- Time spent per item
- Drop-off points
- Total viewers and unique viewers

---

## Mode 2 — Conversational Playlist

A playlist with an AI assistant layer. Viewers can watch at their own pace and ask the AI agent questions about the content at any time. The AI draws on your product knowledge base (populated from your AI Studio content) to answer questions accurately.

**Best for:**
- Top-of-funnel prospect demos (buyer-led exploration)
- Customer education portals where viewers have specific questions
- Partner and reseller enablement
- Pre-sales evaluation content

**How it works:**
1. Click **New Playlist** → **Conversational Playlist**.
2. Add content items from your library.
3. Configure the AI agent's knowledge scope (which content and docs it can draw on for answers).
4. Optionally add a welcome message from the AI agent.
5. Publish and share.

Viewers watch the content and can type or voice questions at any point. The AI agent responds in real time. Questions and answers are logged and available in the lead intelligence report.

**Analytics available:**
- Everything in Static Playlist, plus:
- Questions asked (full log)
- Topics viewers asked about most
- Moments where viewers paused to ask questions (engagement indicators)

---

## Mode 3 — AI Demo Agent Guided Session

The most advanced and highest-converting mode. An AI agent takes an active role from the first moment — greeting the prospect, asking qualifying questions, routing them to the most relevant content based on their answers, and scoring their buying intent throughout the session.

**Best for:**
- Top-of-funnel sales qualification (replace or supplement scheduled intro demos)
- Mid-funnel prospect nurture (follow-up after initial interest)
- Account-based marketing (personalised demo experiences at scale)
- Presales technical evaluation sessions
- Conference and event demo kiosks

**How it works:**
1. Click **New Session** → **AI Demo Agent Guided Session**.
2. Configure the agent:
   - **Welcome message** — how the agent introduces itself and the demo
   - **Qualifying questions** — the questions the agent asks at the start (see [AI Demo Agent](ai-demo-agent) for full configuration options)
   - **Content routing rules** — which content to show based on each answer
   - **Fallback behaviour** — what happens if a question goes unanswered or the viewer skips qualification
3. Add your content items to the session library.
4. Configure CRM sync so lead profiles are pushed automatically (see [Lead Intelligence](lead-intelligence)).
5. Publish and share the link, or embed it on your website or landing page.

**Analytics available:**
- Everything in Conversational Playlist, plus:
- Qualification scores per visitor
- Full CRM lead intelligence report
- Routing path taken per visitor
- Intent signal timeline
- Meeting bookings attributed to Hub sessions

---

## Choosing the right mode

| Scenario | Recommended mode |
|---|---|
| New customer onboarding | Static Playlist |
| Internal training and L&D | Static Playlist |
| Product knowledge base | Conversational Playlist |
| Top-of-funnel website demo | AI Demo Agent Guided Session |
| Sales follow-up after a call | Conversational Playlist or Static Playlist |
| Account-based marketing outreach | AI Demo Agent Guided Session |
| Event demo kiosk | AI Demo Agent Guided Session |
| Partner/reseller enablement | Conversational Playlist |

You can have multiple playlists and sessions active simultaneously under a single workspace. There is no limit to the number of playlists or sessions.
