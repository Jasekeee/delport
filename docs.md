---
title: Documentation
permalink: /docs/
---

# Documentation

**Front Desk for Jira Service Management** — walk-up queue and QR check-in, no login.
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
4. **Set up the queue.** In the service space, open the **Front Desk** queue page and select **Create queue**. It
   starts with two desks and four reasons. In the **•••** menu, change the reasons people pick on their phone with
   **Visit reasons** (up to 6, in the order you want) and set **Opening hours** if the desk keeps them. **Queue and
   desks** changes the queue name (up to 40 characters) and the desks (1 to 10, up to 20 characters each). Don't use
   people's names as desk names, the wall screen is public.
5. **Print the QR poster.** Select **Print QR poster**: a page with the queue name and a large QR code opens in a new
   tab. Select **Print poster** and put it where people queue.
6. **Open the wall screen** on the TV. Select **Open wall screen**, move the new tab to the TV and click the screen
   once: it fills the whole screen and the Jira menus disappear.

Want to try it before real visitors arrive? In the **•••** menu, select **Load demo data** (it asks first, then adds
six people waiting, with made-up addresses at example.com) or **Simulate visitors** (a new visitor every 20 to 40
seconds, for 10 minutes). Demo visitors are marked **Demo** in the console. A demo visitor you call becomes a request
in Jira titled "Demo visit". **Remove demo data** deletes the demo visitors and their addresses, closes their requests
and takes them out of today's numbers.

## How it works

- **Visitors** scan the QR code, pick a reason and get a number. Their phone shows how many people are ahead and
  updates by itself. No account is needed.
- **The wall screen** shows the number being served and the desk, the two calls before it, how many people wait and
  the QR code to join.
- **Agents** open the queue in their service space, select **Call next**, then **Done** or **No-show**. When an
  agent calls a visitor, the visit becomes a request in Jira Service Management, so the team can see real walk-up
  demand. If two agents select **Call next**
  at the same moment, each gets a different visitor. Under the queue name, the console shows today's numbers:
  served, the median wait and no-shows.
- **The day ends at midnight** in the queue's time zone. If the queue is open and people are still waiting or at a
  desk, their day goes on until they have been served, and new numbers start after that. Closing the queue later that
  night doesn't end it for them. If the queue is closed, the
  people waiting are taken off, and the requests of those still at a desk are closed with the comment "Closed
  automatically at the end of the day".
- **Close queue** stops new numbers only. While someone waits or is at a desk, the wall screen keeps showing the
  calls, with "Closed for new visitors" at the bottom.
- **Too many numbers at once.** A queue gives out at most 10 new numbers a minute. When 8 or more come in within a
  minute, the console says "Numbers are coming in unusually fast." with **Close queue** and **Remove all waiting**.

## Troubleshooting

| What you see | What to do |
|---|---|
| The portal asks visitors to log in | Turn on both settings in step 2, and set the space to **Open** (step 3). |
| The wall screen still shows Jira menus | Click the screen once. Browsers need one click before a page can go full screen. |
| The wall screen says **Reconnecting** | The screen has had no answer for 30 seconds. It keeps the last numbers and keeps trying; check the TV's network. |
| The visitor's phone updates a few seconds late | That is expected. Visitors who are not logged in get updates every 5 seconds. Agents see changes at once. |
| The console says "Couldn't create a Jira request for this visit." | Jira did not answer when the visitor was called. Serve the visitor as usual; the visit still counts in today's numbers. |
| The console says "Couldn't create a Jira request: every request type here has extra required fields." | Front Desk fills in only Summary and Description. In the service space, add a request type (for example "Walk-up visit") that has both and requires nothing else. The next Call next uses it. |
| Something else | See [Support](../support/). |

## Known limitations

- A queue belongs to the first service space whose agent creates it. Agents of other service spaces can't open it.
- The site has one queue.
- If a visitor's day goes on past midnight, the email they gave before midnight may be gone when they are called.
  They can tell it at the desk.

## Data and uninstalling

What the app stores and how to delete it is described in the [privacy policy](../privacy/). To remove the app, go to
⚙ **Settings** → **Apps** → **Manage apps** and select **Uninstall**.
