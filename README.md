# LeadPilot n8n

[![GitHub issues](https://img.shields.io/github/issues/vergiLgood1/leadpilot-n8n)](https://github.com/vergiLgood1/leadpilot-n8n/issues)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Production-ready n8n automation for AI-powered B2B lead scoring, lead routing, sales notification, CRM-ready logging, and personalized auto-response.

LeadPilot helps sales teams respond to qualified inbound leads in minutes instead of hours by combining structured validation, AI scoring, Slack alerts, Google Sheets logging, and Gmail-based follow-up emails.

## What This Project Solves

B2B teams often receive inbound leads from forms, landing pages, events, and ads. Sales teams then manually inspect each lead, decide who should be contacted first, write a response, and update a spreadsheet or CRM. This creates slow response times and missed high-intent opportunities.

LeadPilot automates that process end to end:

- Captures new leads from an n8n webhook.
- Validates required data and detects duplicates.
- Classifies business vs free email domains.
- Scores each lead from 1 to 100 using an AI scoring model.
- Routes leads into Hot, Warm, or Cold categories.
- Sends Hot Lead alerts to Slack by default.
- Sends personalized Gmail auto-responses.
- Stores clean lead records and audit logs in Google Sheets.
- Keeps provider alternatives open for Discord, Telegram, Resend, Brevo, HubSpot, or Pipedrive.

## Architecture

```text
Lead Form / Landing Page
  -> n8n Webhook
  -> Payload Normalization
  -> Validation + Duplicate Check
  -> Email Domain Classification
  -> Optional Enrichment
  -> AI Lead Scoring
  -> JSON Output Validation
  -> Hot/Warm/Cold Routing
  -> Google Sheets Lead Database
  -> Gmail Auto-Responder
  -> Slack Sales Notification
  -> Audit Log + Error Handling
```

## Default Stack

- Automation: n8n
- AI: OpenAI-compatible API
- Notification: Slack webhook
- Email: Gmail SMTP
- Database: Google Sheets
- Documentation: Markdown

## Repository Structure

```text
.
├── workflows/
│   ├── leadpilot.production.json
│   └── README.md
├── docs/
│   ├── architecture.md
│   ├── error-handling.md
│   ├── google-sheets-schema.md
│   ├── portfolio-case-study.md
│   ├── scoring-model.md
│   ├── security.md
│   └── setup-guide.md
├── examples/
│   ├── cold-lead.json
│   ├── hot-lead.json
│   ├── warm-lead.json
│   └── webhook-response.json
├── prompts/
│   ├── email-generation-prompt.md
│   └── lead-scoring-system-prompt.md
├── .env.example
└── README.md
```

## Lead Categories

| Category | Score | Action |
| --- | ---: | --- |
| Hot Lead | 80-100 | Notify Slack immediately, send personalized email, mark for urgent sales follow-up. |
| Warm Lead | 50-79 | Send educational email, store for nurture, mark for later follow-up. |
| Cold Lead | 0-49 | Store lead, send low-pressure response, avoid urgent sales interruption. |

## Business Impact Statement

> Built an AI-powered lead scoring system using n8n, OpenAI-compatible AI, Google Sheets, Slack, and Gmail. The workflow captures inbound leads, validates and scores them automatically, routes high-intent prospects to sales in real time, and sends personalized responses within minutes.

Example portfolio metric:

> Reduced lead response time from 24 hours to under 2 minutes while automating lead qualification and ensuring every Hot Lead is routed to sales instantly.

## Quick Start

This repository ships production-ready workflow templates for self-hosted n8n and n8n Cloud. After import, connect your own n8n credentials and configuration values before activating it.

1. Import `workflows/leadpilot.production.json` for self-hosted n8n or `workflows/leadpilot.n8n-cloud.json` for n8n Cloud.
2. Create a Google Sheet using `docs/google-sheets-schema.md`.
3. Configure credentials for Google Sheets, Gmail SMTP, Slack webhook, and your AI provider.
4. For self-hosted n8n, create environment variables using `.env.example` as reference. For n8n Cloud, replace the `REPLACE_WITH_*` placeholders inside the imported workflow.
5. Test the webhook with `examples/hot-lead.json`.
6. Verify the lead appears in Google Sheets, Slack receives an alert, and Gmail sends the auto-response.

See `docs/setup-guide.md` for the full setup.

## Demo Payload

```json
{
  "name": "Andi Pratama",
  "email": "andi@growthlabs.id",
  "company": "GrowthLabs ID",
  "job_title": "Founder",
  "company_size": "25-50",
  "budget": "Rp25.000.000+",
  "timeline": "Within 30 days",
  "pain_point": "We receive many demo requests but our sales team responds too slowly and loses qualified leads.",
  "source": "Website Demo Form",
  "website": "https://growthlabs.id"
}
```

## Roadmap

- HubSpot/Pipedrive CRM sync.
- Clearbit/Apollo/Hunter company enrichment.
- Admin approval step for AI-generated email.
- Weekly performance digest.
- Lead owner assignment based on territory or segment.
- Dashboard for conversion analytics.

## License

MIT
