---
title: Documentation
permalink: /docs/
---

# Documentation

**Front Desk** (working name) is a walk-up queue for Jira Service Management.
*This page describes version 1, which is in development in December 2026. It will be updated before release.*

## What you need

- Jira Service Management Cloud, any plan, including Free.
- A site admin to install the app and turn on two settings.

## Set up in 5 minutes

1. **Install the app** from its installation link or the Marketplace.
2. **Let visitors in without logging in.** Go to ⚙ **Settings** → **Jira apps** → **Help center permissions**.
   Select **Allow customers to create accounts**, then **Customers can access and send requests from the portal
   without logging in**, and select **Save**.
3. **Open the service space to everyone.** In the service space that runs the desk, set its channel access to
   **Open**. See
   [Change service space customer permissions](https://support.atlassian.com/jira-service-management-cloud/docs/change-project-customer-permissions/).
4. **Add your desks.** Open the app's settings page, add a desk (for example "IT desk, floor 2") and the reasons
   people come (for example "Laptop", "Access", "Pick up equipment").
5. **Print the QR poster** for each desk from the same page and put it where people queue.
6. **Open the wall screen** on the TV: in Jira, go to **Apps** → **Now serving**. Click **Full screen**
   once and the Jira menus disappear.

Want to try it before real visitors arrive? Select **Load demo data** on the settings page.

## How it works

- **Visitors** scan the QR code, pick a reason and get a number. Their phone shows how many people are ahead and
  updates by itself. No account is needed.
- **The wall screen** shows the number being served and the desk.
- **Agents** open the queue in their service space, select **Call next**, then **Done**. Each visit becomes a
  request in Jira Service Management, so the team can see real walk-up demand. If two agents select **Call next**
  at the same moment, each gets a different visitor.
- **Tracking code:** after a visit, the visitor gets a short code. Entering it on the portal shows the stage of their
  request (for example "In progress"), and nothing else.

## Troubleshooting

| What you see | What to do |
|---|---|
| The portal asks visitors to log in | Turn on both settings in step 2, and set the space to **Open** (step 3). |
| A request form says "We couldn't load this request" | That request type is closed to visitors who are not logged in. Pick another one in the app's settings. |
| The wall screen still shows Jira menus | Click **Full screen** on the screen. Browsers need one click before a page can go full screen. |
| The visitor's phone updates a few seconds late | That is expected. Visitors who are not logged in get updates every 5 seconds. Agents see changes at once. |
| Something else | See [Support](../support/). |

## Data and uninstalling

What the app stores and how to delete it is described in the [privacy policy](../privacy/). To remove the app, go to
⚙ **Settings** → **Apps** → **Manage apps** and select **Uninstall**.
