---
title: "Managing Seats"
description: "Add, remove, and manage team members in your demoKraft AI workspace."
---

## How seats work

Each seat corresponds to one team member who can log in and use demoKraft AI. The number of included seats depends on your plan:

| Plan | Included seats |
|---|---|
| Free Trial | 1 |
| Starter | 1 |
| Growth | 4 |
| Enterprise | Custom |

Additional seats can be added to Starter and Growth plans at any time (see [Purchasing additional seats](#purchasing-additional-seats) below).

---

## User roles

demoKraft AI has three roles:

| Role | Capabilities |
|---|---|
| **Admin** | Full access to all projects, workspace settings, team management, and billing |
| **Creator** | Create and edit projects, access the content library, view analytics. Cannot access billing or workspace settings |
| **Viewer** | View and comment on projects. Cannot create, edit, or export content |

Viewer seats do not count against your seat limit. You can have an unlimited number of Viewers.

---

## Inviting a team member

1. Go to **Settings → Team**.
2. Click **Invite Member**.
3. Enter the team member's email address.
4. Select their role: **Admin** or **Creator**.
5. Click **Send Invite**.

The invitee receives an email invitation. They must create their own password or sign in with Google. Once they accept, they appear in the Team list with **Active** status.

> **Pending invites** expire after 7 days. To resend an invite, click the three-dot menu next to the pending invite and select **Resend**.

---

## Changing a team member's role

1. Go to **Settings → Team**.
2. Click the three-dot menu next to the team member's name.
3. Select **Change Role**.
4. Choose the new role and confirm.

Role changes take effect immediately.

---

## Removing a team member

1. Go to **Settings → Team**.
2. Click the three-dot menu next to the team member's name.
3. Select **Remove from Workspace**.
4. Confirm the removal.

Removed members lose access immediately. Their projects are retained in the workspace and are accessible to Admins and other Creators. Content they created is not deleted.

---

## Purchasing additional seats

If you need more Creator seats than your plan includes:

1. Go to **Settings → Billing**.
2. Click **Add Seats**.
3. Enter the number of additional seats needed.
4. Confirm the additional monthly cost and complete purchase.

**Additional seat pricing:**

| Plan | Additional seat cost |
|---|---|
| Starter | $15/month per seat |
| Growth | $30/month per seat |

> Additional seats are billed monthly, prorated from the date of purchase. They are included in your annual billing discount if you are on an annual plan.

---

## Transferring workspace ownership

To transfer Admin ownership of the workspace to another team member:

1. Ensure the new owner has an **Admin** role (invite them and assign Admin if needed).
2. Go to **Settings → Workspace**.
3. Click **Transfer Ownership**.
4. Select the new owner and confirm.

The original owner is downgraded to Admin. Billing is not affected — the payment method remains the same unless updated.

To change the billing contact, see [Billing](billing).

---

## Enterprise team management

Enterprise plan workspaces have access to additional team management features:

- **Directory sync** — Automatically provision and deprovision users via your identity provider (Okta, Azure AD, Google Workspace) using SCIM
- **Role-based access control** — Create custom roles with granular permissions
- **Audit log** — Full log of team member actions (access, exports, settings changes)

Contact [support@demokraft.ai](mailto:support@demokraft.ai) to enable Enterprise team management features.
