# Agent Flow: Real-Estate CRM

A real-estate CRM. Sales reps work their leads, talk to customers on WhatsApp and close deals in one place. Managers get dashboards and lead distribution. The pictures show the new design with demo data and invented people.

![Dashboard in the new design](images/dashboard.png)

<p>
  <img src="images/leads.png" width="49%" alt="Leads list">
  <img src="images/reports.png" width="49%" alt="Reports">
</p>

<p align="center">
  <img src="images/phone-today.png" width="30%" alt="Phone app: today">
  <img src="images/phone-team.png" width="30%" alt="Phone app: team">
  <img src="images/phone-properties.png" width="30%" alt="Phone app: properties">
</p>

## Features

- **Leads:** distribution, duplicate detection, follow-ups, scoring from the reps' comments
- **Property portal connection:** leads arrive by themselves, ads are posted from the CRM
- **WhatsApp assistant** that collects what a buyer is looking for and hands over to a person
- **AI assistant and analysis** for managers
- Many companies on one system, a mobile app, a report dashboard with Excel and PDF, Arabic and English

## My role: security and backend
I work on it in a team of four. The new design and most of the new AI agents are my teammates' work.

- **Security fixes:** requests to private addresses (SSRF and DNS rebinding), formulas in CSV exports, a password-reset page that revealed which emails exist, a stricter content security policy, safer sessions
- **Property portal connection:** I wrote most of it: lead intake, ad posting, daily featured ads with an off switch, and alerts when it stops working
- **WhatsApp assistant:** part of the first version, including tests from real conversations and shorter prompts
- **Operations:** live releases that go to a test server first, faster deploys, app updates without a new install

**December 2026** (69 of the team's 177 merged pull requests):

- The report dashboard, with Excel, PDF and scheduled emails
- The operators' console: safer sessions, separate accounts for each operator, current versions of its packages
- Database backups every four hours, and a written guide to restore on a new server
- Follow-up reminders at the right time, task buttons that really save, and many pages fully in Arabic

## Tech stack
Node.js · Express · PostgreSQL · Drizzle ORM · Socket.IO · Claude API · Expo (React Native) · Next.js · AWS · Jest

> **The source code is private** (client or team project). This page shows what was built and my part in it. I am happy to walk through the design and the decisions in an interview.
