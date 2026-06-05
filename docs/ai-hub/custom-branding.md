---
title: "Custom Branding and Domain"
description: "Host your Hub on your own domain with full brand control — no demoKraft AI branding visible to buyers."
---

## Overview

By default, your AI Hub content is hosted at `[your-workspace].demokraft.ai`. With custom branding and a custom domain, visitors see only your company's brand — your logo, your domain, your colours — with no reference to demoKraft AI.

Custom domain and branding are available on **Growth and Enterprise plans**.

---

## Setting up a custom domain

### Step 1 — Add your domain

1. Go to **Settings → Custom Domain**.
2. Enter the subdomain you want to use (e.g. `demos.acmecorp.com` or `hub.acmecorp.com`).
3. Click **Add Domain**.

### Step 2 — Configure your DNS

demoKraft AI will provide a CNAME record to add to your domain's DNS settings.

| Type | Host | Value |
|---|---|---|
| CNAME | `demos` (or your chosen subdomain) | `cname.demokraft.ai` |

1. Log in to your domain registrar or DNS provider (e.g. Cloudflare, GoDaddy, Namecheap).
2. Add the CNAME record exactly as shown.
3. DNS propagation typically takes 5–30 minutes.

### Step 3 — Verify and activate

1. Return to **Settings → Custom Domain** in demoKraft AI.
2. Click **Verify DNS**.
3. Once verified, click **Activate**. SSL is provisioned automatically — your domain will be served over HTTPS.

Your Hub content is now accessible at your custom domain.

> **Note:** All existing share links (`[workspace].demokraft.ai/...`) continue to work after activating a custom domain. You can update them to the new domain at your own pace.

---

## Brand kit configuration

Configure your brand assets in **Settings → Brand Kit**:

### Logo
Upload your company logo in SVG format (preferred) or PNG with a transparent background.

- **Dark logo** — used when the Hub background is dark (the default Hub player theme)
- **Light logo** — used when the Hub background is light (e.g. embedded in a white-background page)

The logo appears in:
- The Hub player header
- The Intro and Outro motion scenes (if used)
- The step-by-step doc header
- The email notifications sent from Hub (e.g. "Your demo is ready to view")

### Colours

| Setting | Where it applies |
|---|---|
| **Primary colour** | Buttons, links, active states, progress bars |
| **Secondary colour** | Accents, badges, highlights |
| **Background colour** | Hub player background (defaults to dark if left blank) |
| **Text colour** | Body text in step-by-step docs |

### Fonts

Upload custom font files (TTF or OTF) to use in step-by-step docs and motion scenes. Web-safe fallbacks are applied automatically if fonts fail to load.

---

## Email sender customisation

Hub sends automated emails to visitors (e.g. session recap, meeting confirmation, follow-up). By default these are sent from `noreply@demokraft.ai`.

To send from your domain:

1. Go to **Settings → Email Sender**.
2. Enter your desired sender address (e.g. `demos@acmecorp.com`).
3. Add the required SPF and DKIM records to your DNS (shown in settings).
4. Verify and activate.

Emails will now show your company name and domain as the sender.

---

## Removing the demoKraft AI badge

On the **Growth plan** and above, the "Powered by demoKraft AI" badge is removed from:
- The Hub player footer
- Step-by-step docs
- Email footers

On the **Free Trial and Starter plan**, the badge is displayed. To remove it, upgrade to Growth or above.

---

## Embedding Hub content

Your Hub playlists and sessions can be embedded directly in your website, product, or CRM using an embed code:

1. Open any playlist or session in AI Hub.
2. Click **Share → Embed**.
3. Copy the `<iframe>` code and paste it into your page.

The embedded player uses your brand colours and logo automatically if Brand Kit is configured.

**Embed options:**
- **Responsive** (recommended) — adapts to the container width
- **Fixed size** — specify exact pixel dimensions
- **Autoplay** — starts playing when the page loads (Off by default; use with caution for accessibility)
- **Controls** — show or hide the player controls bar
