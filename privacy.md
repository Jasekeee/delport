---
title: Privacy policy
permalink: /privacy/
---

# Privacy policy

Last updated: 7 December 2026

This policy covers the Jira Service Management app **Front Desk** (working name) and its test build
**Front desk spike**, both made by **Delport**. Delport is an independent developer based in Kazakhstan, not a
company. Delport, not Atlassian, is responsible for how the app processes data.

## What the app does

The app runs a walk-up queue for a service desk. Visitors scan a QR code, take a number and watch their place in
line. A wall screen shows who is being served, and agents call the next visitor from the queue. In its "place" mode,
visitors can see whether a problem at a location has already been reported and press "Me too".

## What the app stores

The app stores data only in Atlassian's Forge hosted storage, inside your Atlassian site. It stores:

- **Queue tickets:** the ticket number, desk, the reason the visitor picked from a list, the status, the time
  stamps (checked in, called, finished), and the Atlassian account ID of the agent who called the ticket.
- **Place reports:** the place code, how many people pressed "Me too", and a status. The app does not record who
  pressed it.
- **Tracking codes:** a random code linked to the key of a request, so a visitor can look up the stage of their
  request.
- **Settings:** desks, reasons, places and display texts that your admin enters.
- **Email addresses:** only if a visitor types one, for example to raise a request. The app passes the address to
  Jira Service Management, which stores it with the request under Atlassian's terms. The app does not keep its own
  copy.
- **Test build only:** technical counters, such as the number of calls per hour, and test results. These contain no
  personal data.

## What the app does not do

- It sends no data outside Atlassian's cloud, because the app makes no calls to external servers.
- It uses no analytics, tracking cookies or advertising.
- It does not use AI to process your data.
- It does not sell data.

## Who can see the data

- Agents and admins of your site, according to their Jira permissions.
- Visitors who are not logged in see only queue numbers, how many people are ahead of them, the status of a place
  (as a number of reports), and the stage of a request when they enter its tracking code. They never see other
  visitors' names, emails or request details.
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

## How long data is kept, and how to delete it

- Data stays until your site admin deletes it or uninstalls the app.
- When the app is uninstalled, Atlassian deletes its storage according to Atlassian's data retention policy. See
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
