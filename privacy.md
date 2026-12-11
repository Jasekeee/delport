---
title: Privacy policy
permalink: /privacy/
---

# Privacy policy

Last updated: 11 December 2026

This policy covers the Jira Service Management app **Front Desk for Jira Service Management** and its test build
**Front desk spike**, both made by **Delport**. Delport is an independent developer based in Kazakhstan, not a
company. Delport, not Atlassian, is responsible for how the app processes data. Delport acts as a data processor for the customer.

## What the app does

The app runs a walk-up queue for a service desk. Visitors scan a QR code, take a number and watch their place in
line. A wall screen shows who is being served, and agents call the next visitor from the queue.

## What the app stores

The app stores data only in Atlassian's Forge hosted storage, inside your Atlassian site. It stores:

- **Queue entries:** the number, desk, the reason the visitor picked from a list, the status, the time stamps
  (checked in, called, finished), the key of the Jira
  request created when the visitor is called (for example `IT-142`), and a scrambled form (hash) of the visitor's key
  described below.
- **Settings:** the queue name, desks, reasons, time zone and, if your admin turns them on, opening hours that your admin enters.
  When a reason is removed, its name is kept, so that visits that still carry it show the right reason. The app also
  keeps the desk each agent last chose, under a scrambled form of the agent's account ID, for 30 days after last use.
- **Today's counters:** how many visitors were served and did not come, and how many waited how many minutes, for
  the day line in the console. No numbers, names or addresses.
- **Demo data:** if an agent uses **Load demo data** or **Simulate visitors**, the app adds made-up visitors, marked as
  demo, with made-up addresses at example.com, and a list of their numbers so that **Remove demo data** deletes exactly
  them and their addresses. They are stored and expire like other queue entries. Their Jira requests are titled
  "Demo visit", and **Remove demo data** closes them.
- **A secret key for fingerprints:** one random key per site, made by the app and kept in the app's storage, used
  only to make the email fingerprints described below.
- **Email addresses:** only if a visitor types one while waiting, or an agent types one in at the desk. The address
  is not verified. The app keeps it in a
  separate record next to the visitor's number. Anonymous visitors and the wall screen never see it. The app deletes
  the address:
  - when the visitor is called and the app has written the address to the Jira Service Management request created
    for the visit (an address the agent types in at the desk is kept until Done or No-show, so the console can show
    it);
  - when the visitor leaves the queue;
  - when an agent marks the visit Done or No-show, or uses **Remove all waiting** or **Clear today's queue**;
  - in every other case, at the end of the queue's day, and never more than 23 hours after it was given: each
    address is stored with an expiry time at the queue's midnight or 22 hours after it was given, whichever comes
    first, and the app's hourly clean-up deletes it within the hour after that. As a second safeguard, the storage
    itself removes an expired address within 48 hours, even if the clean-up could not run.

  Agents look up the visitor's open requests with their own Jira permissions; the visitor's screen never shows them.
- **The visit request in Jira Service Management:** when an agent presses Call next, the app creates one request in
  that agent's name, in the service project where the queue is set up. It contains the visit number, the reason, the
  desk, the day and, if one was given, the email marked as not verified. The visitor is never added to the request
  as a participant. The app also attaches a small property to the request with a one-way fingerprint of the email
  (not the address itself), so the console can show the same person's earlier visits, and the outcome. The
  fingerprint is made with your site's secret key (HMAC-SHA-256), so it can't be matched to an address without
  that key, and fingerprints from different sites don't match each other. At Done or
  No-show the app adds the outcome as an internal comment and resolves the request. These requests are ordinary
  Jira data: they follow your site's own retention, permissions and deletion, not the app's.
- **Test builds only** (development, never installed on customer sites): the test build stores technical counters,
  such as the number of calls per hour; the test app stores test queues with made-up data and deletes them at the
  end of each test run. Neither contains personal data.

On the visitor's phone, the browser keeps one random key for the day, so that a visitor who closes the page and
scans the code again returns to their own number. The key identifies the queue entry, not the person, is never put
in a web address, and is not used for tracking. It stops working at the end of the day.

A browser that shows the wall screen keeps one setting that says so, so that the screen starts dark after a reload.
It holds no personal data.

If the visitor adds a work email, their own browser keeps only a shortened form of it next to the key (the first three
characters of the name and the domain, like "a.k•••@company.com"), so the page can show "Added a.k•••@company.com"
after it is reopened. The full address is never kept in the browser. The shortened form is removed from the phone when
the visit ends, when the visitor leaves the queue, or the next time the page is opened on a later day.

## What the app does not do

- It sends no data outside Atlassian's cloud, because the app makes no calls to external servers.
- It uses no analytics, tracking cookies or advertising.
- It does not use AI to process your data.
- It does not sell data.

## Who can see the data

- Agents and admins of your site, according to their Jira permissions.
- The wall screen shows only the queue name, the numbers being called with their desks, and how many people wait.
- Visitors who are not logged in see only queue numbers, how many people are ahead of them, the desk that calls
  them and the estimated wait. They never see other visitors' names, emails or request details.
- Delport does not receive the data stored on your site: the app does not send it to us, and we have no tool to
  read it. Atlassian shows Delport usage metrics and error logs. The app is written so that these do not contain
  personal data.

## Sharing

Delport shares data with no one. Atlassian hosts the app and its storage, and Atlassian's
[privacy policy](https://www.atlassian.com/legal/privacy-policy) covers that hosting.

## Where data is stored

Data is stored in Forge hosted storage, in the same location as your site's data residency setting. If your site
uses the "Global" setting, Atlassian chooses the regions. See
[Forge data residency](https://developer.atlassian.com/platform/forge/data-residency/).

All data the app stores (queue entries, settings, today's counters, demo data, the secret key and email addresses) is in scope for data residency and moves with your site. Visit requests are ordinary Jira data and follow Jira's own data residency.

## How long data is kept, and how to delete it

- Email addresses: deleted within an hour after the end of the queue's day, and never more than 23 hours after
  they were given, as described above; at most 48 hours after their expiry if the clean-up cannot run.
- Queue entries: 30 days after their last change, they expire and Atlassian removes them within 48 hours. An agent
  can delete all of today's entries and email addresses at once with **Clear today's queue** in the queue's menu.
  A visit's history stays in its Jira Service Management request, not in the app.
- Settings stay until your admin changes them or the app is uninstalled.
- When the app deletes data, the app can no longer read it. Atlassian keeps a deleted copy for a limited time so
  that it can restore data deleted by mistake, then destroys it, backups included, under its data retention policy.
- When the app is uninstalled, Atlassian keeps its storage for 28 days, so that it can be restored if the app is
  reinstalled within 21 days, and then destroys it under the same policy. See
  [Data lifecycle for Forge hosted storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).
- Requests created in Jira Service Management stay in Jira. They are deleted the normal Jira way.
- If you visited a desk and want your data removed, ask the service desk team that runs the queue, because they
  control the site. You can also write to us and we will help.

## Children

The app is not meant for children under 16.

## Changes to this policy

If this policy changes, we will update the date at the top of this page. If a change is important, we will also
announce it in the app's Marketplace listing.

## Contact

Delport — medetkhanzhasulan@gmail.com
