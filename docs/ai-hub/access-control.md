---
title: "Access Control"
description: "Control precisely who can view your Hub content — from public demos to confidential roadmaps."
---

## Overview

AI Hub offers three access control tiers. Choose the level that matches the sensitivity of your content and the audience you are sharing with.

---

## Tier 1 — Open Access

Anyone with the link can view your content. No login or verification required.

**Best for:**
- Public-facing product demos on your website
- Top-of-funnel prospect content shared via sales outreach
- Conference and event demo kiosks
- Partnership and reseller enablement (public tier)

**How to set:**
1. Open your playlist or session settings in AI Hub.
2. Under **Access Control**, select **Open**.
3. Publish and share the link freely.

> **Note:** Even with Open access, the AI Demo Agent can still capture visitor contact details voluntarily (e.g. by asking for an email at the start, or via the CTA). You are not required to capture identity to use the agent.

---

## Tier 2 — Credential-Based Access

Viewers must enter a password or create an account before accessing the content. You control the credentials.

**Best for:**
- Paid customer knowledge bases and onboarding portals
- Training content that should only be accessible to registered users
- Partner portals with tiered content access
- Beta access content shared with selected prospects before public launch

**How to set:**
1. Select **Credential-Based** under Access Control.
2. Choose your credential method:
   - **Single password** — all viewers use the same password (simpler, less secure)
   - **Individual invite links** — each viewer gets a unique link; their identity is tracked from the moment they open it
   - **Email + password accounts** — viewers create an account with their email; you manage the approved email list
3. Save and publish. Share credentials separately from the link.

**Revoking access:**
- For single password: change the password in settings. Existing sessions are immediately invalidated.
- For individual invite links: revoke individual links from the **Viewers** panel.
- For email accounts: deactivate individual accounts from the **Viewers** panel.

---

## Tier 3 — Verified / Whitelisted Access

Only viewers with a verified email address from a whitelisted domain can access the content. No password required — they verify via email OTP.

**Best for:**
- Confidential product roadmaps shared only with named enterprise accounts
- Investor or board-level content (whitelist specific personal emails)
- Sensitive internal content (whitelist your company domain)
- High-value customer content (whitelist named customer domains)

**How to set:**
1. Select **Verified / Whitelisted** under Access Control.
2. Add whitelisted entries:
   - **Entire domain** — e.g. `acmecorp.com` (any verified `@acmecorp.com` email gains access)
   - **Specific email address** — e.g. `cto@acmecorp.com`
3. Save and publish.

**How it works for viewers:**
1. The viewer opens the link and is prompted to enter their email address.
2. They receive a one-time code to their email.
3. They enter the code. If their email or domain is whitelisted, they gain access immediately.
4. Their identity is confirmed — all session activity is attributed to their verified email.

> **Tip:** Whitelisted access is the most effective option for account-based sales. You can share a link with a prospect at a target account, whitelist their domain, and know with certainty that every session viewed from that domain is from a verified employee.

---

## Combining access control with the AI Demo Agent

All three access tiers work fully with the AI Demo Agent. Whitelisted access provides the richest lead data because visitor identity is confirmed at the point of entry — all engagement data is attributed to a named, verified individual.

---

## Per-item access control

You can set different access levels for different items within the same workspace:

- Your public product demo → Open
- Your customer onboarding portal → Credential-Based
- Your enterprise roadmap presentation → Verified / Whitelisted

Each playlist and session has its own independent access control setting.

---

## Enterprise access control features

Enterprise plan customers have access to additional controls:

- **SSO integration** — viewers authenticate via your organisation's identity provider (Okta, Azure AD, Google Workspace)
- **IP allowlist** — restrict access to specific IP ranges (useful for internal tools and VPN-protected environments)
- **Audit log** — full log of every access grant and access attempt, with timestamps and IP addresses

Contact [support@demokraft.ai](mailto:support@demokraft.ai) to enable Enterprise access control features.
