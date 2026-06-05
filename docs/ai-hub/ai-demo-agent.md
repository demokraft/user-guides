---
title: "AI Demo Agent"
description: "Configure your AI agent to greet prospects, ask qualifying questions, and guide them through a personalised demo."
---

## What is the AI Demo Agent?

The AI Demo Agent is demoKraft AI's primary differentiator and the engine behind AI Demo Agent Guided Sessions. It is a conversational AI that takes an active role in each demo session — greeting visitors, understanding their use case, routing them to the most relevant content, answering their questions, and scoring their buying intent throughout.

By the time a sales rep speaks with a prospect who has completed an AI Demo Agent session, they already have a complete engagement profile — what the prospect watched, what they asked, what they skipped, and a qualification score.

---

## Configuring the AI Demo Agent

### Step 1 — Set the agent persona

1. In AI Hub, open your session and go to **Agent Settings**.
2. Configure the **Agent Name** — the name shown to visitors (e.g. _"Alex from demoKraft AI"_ or simply _"Your Guide"_).
3. Write a short **Agent Introduction** — the first message the agent sends when a visitor opens the session (e.g. _"Hi! I'm here to give you a personalised walkthrough of demoKraft AI. To show you the most relevant features, I have a couple of quick questions — it takes less than 60 seconds."_).
4. Choose an **Agent Avatar** — an icon or image shown next to the agent's messages.

### Step 2 — Add qualifying questions

Qualifying questions are asked at the start of the session before content begins. They determine which content path the prospect sees.

1. Click **Add Question**.
2. Enter the question text (e.g. _"Which team are you from?"_).
3. Add answer options (e.g. Sales, Marketing, Customer Success, Product, Other).
4. Mark the question as **Required** or **Optional**.
5. Repeat for up to 5 qualifying questions.

**Recommended qualifying questions for B2B SaaS demos:**
- _"What's your primary role?"_ (Sales / Marketing / Customer Success / Product / Other)
- _"How large is your team?"_ (1–10 / 11–50 / 51–200 / 200+)
- _"What's your biggest challenge today?"_ (open text or multiple choice)
- _"Are you evaluating solutions for immediate purchase?"_ (Yes, within 30 days / Yes, within 90 days / Researching / Just browsing)

### Step 3 — Configure content routing

Content routing maps each qualifying answer to a specific content path.

1. In the **Routing** panel, you will see your qualifying questions listed.
2. For each answer option, click **Set Content Path** and choose which videos/docs to show.

**Example routing logic:**

| Answer | Content path |
|---|---|
| Role = Sales | Sales demo video → Lead qualification use case → CRM integration walkthrough |
| Role = Customer Success | Onboarding walkthrough → Knowledge base setup → Help doc creation |
| Team size = 200+ | Enterprise features video → Access control walkthrough → SSO setup guide |

Prospects who give different answers see a completely different content sequence — even though they are sharing the same session link.

### Step 4 — Configure fallback behaviour

Set what happens if a visitor skips the qualifying questions or if no routing rule matches their answers:

- **Default content path** — a general product overview shown when no specific routing applies
- **Skip handling** — if the visitor skips all questions, choose whether to show the default path or prompt them once more

### Step 5 — Set the knowledge base scope

The AI agent can answer questions from visitors at any point during the session. Configure which knowledge sources it can draw on:

1. Go to **Knowledge Base** in Agent Settings.
2. Toggle on the content items the agent should use when answering questions (your Hub videos, docs, and GIFs).
3. Optionally add a **Custom FAQ** — a list of specific questions and answers that override the AI's default responses (useful for pricing questions, security questions, or common objections).

> **Tip:** Add your product's FAQ page URL to the Custom FAQ section. The agent imports it automatically and will answer those questions accurately.

---

## Agent behaviour during a session

During a session, the agent:

1. Sends a **welcome message** and the first qualifying question
2. Acknowledges each answer and transitions naturally to the next question
3. Introduces the relevant content based on the routing logic
4. Appears as an **in-session chat panel** while the video plays — visitors can type questions at any time
5. Answers questions using the configured knowledge base
6. At the end, delivers a **closing message** with a CTA (configurable — e.g. book a meeting, start a free trial, contact sales)

---

## Testing your agent

Before publishing:

1. Click **Preview Session** to run through the full experience as a visitor.
2. Test each qualifying answer path to verify routing is correct.
3. Ask the agent questions that your prospects are likely to ask and review its answers.
4. Adjust the knowledge base or Custom FAQ if the agent gives inaccurate answers.

---

## Viewing agent performance

In the **Analytics** panel, the Agent Performance section shows:

- Questions answered vs. questions skipped
- Most common qualifying answers (helps you understand your audience)
- Most asked questions during sessions (identifies gaps in your demo content)
- Visitor satisfaction — thumbs up/down rating shown after each agent response

See [Analytics](analytics) for the full reporting guide.
