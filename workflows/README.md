# Workflows

This directory contains two workflow exports:

- `leadpilot.production.json` for self-hosted n8n deployments that can use environment variables.
- `leadpilot.n8n-cloud.json` for n8n Cloud users who configure values directly in nodes and credentials.

Import the file that matches your deployment.

The workflow is designed as a production-ready template. After import, replace placeholder credentials and map Google Sheets columns according to `docs/google-sheets-schema.md`.

## n8n Cloud Setup

Use `leadpilot.n8n-cloud.json` when you do not have access to server-level environment variables.

After importing, replace these placeholders in the workflow:

- `REPLACE_WITH_GOOGLE_SHEET_ID` in the Google Sheets nodes.
- `REPLACE_WITH_OPENAI_API_KEY` in `HTTP Request - AI Lead Scoring`.
- `REPLACE_WITH_SLACK_WEBHOOK_URL` in `Slack - Notify Hot Lead`.
- `REPLACE_WITH_SENDER_EMAIL` in `Email - Gmail Auto Response`.
- `REPLACE_WITH_REPLY_TO_EMAIL` in `Email - Gmail Auto Response`.

Then connect these credentials in n8n Cloud:

- Google Sheets OAuth credential.
- Gmail SMTP credential.
- Any credential required by your HTTP/OpenAI setup if you move the API key out of the node.

Default providers:

- Native Slack node for Hot Lead alerts. Connect a Slack OAuth credential and channel before enabling this node.
- Gmail SMTP for auto-response emails.
- Native OpenAI node for AI scoring.
- Google Sheets for lead records and audit logs.

Alternative providers can be connected by replacing the Slack or Gmail nodes with Discord, Telegram, Resend, Brevo, HubSpot, or Pipedrive nodes.
