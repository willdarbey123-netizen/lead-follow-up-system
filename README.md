# A lead follow-up system that files, chases and reports

The lead list and follow-up system I built to find new work for my own business. I run it every working day.

![A list of leads showing where each one has got to, the next step and who acts](images/lead-list.png)

## The problem

Following up is the job that slips when you are busy. I wanted every new lead filed, followed up on time and never forgotten, without turning into a nuisance.

## What it does

- Files each new company I would like to work with, and checks it is not already on the list.
- Sends the first email and up to two follow-ups automatically, with days between them.
- Reads replies every 15 minutes and sorts them: interested, a question, not now, no thanks, stop or unclear.
- Shows me replies in Slack. When I ask, it drafts an answer, and nothing goes until I approve it.
- Posts a report in Slack at 16:00 each weekday.

## How it works

![Five steps: lead is filed, emails go out, replies are read, I answer, daily report](images/how-it-works.png)

## What keeps it safe

- When someone says stop, the code blocks their company and the system sends them nothing more.
- It has a daily limit and does not send at weekends.
- If emails start coming back undelivered, new emails and follow-ups pause until I restart them.

## Where this could fit

Any business that takes in leads or sends out quotes, then loses track of who to chase. Mine chases leads. Chasing quotes would work in a similar way.

**Built with:** Python, Google Sheets, Slack (team chat) and Claude (the AI). It is my own system, not built on off-the-shelf sales software such as HubSpot or GoHighLevel.

## About this page

This is a showcase. The code, the email wording and the way leads are chosen are private. The pictures are drawn, not screenshots. The businesses and figures in them are made up.

© 2026 Practical Automation Limited. All rights reserved.
