# Workflows

Import `leadpilot.production.json` into n8n.

The workflow is designed as a production-ready template. After import, replace placeholder credentials and map Google Sheets columns according to `docs/google-sheets-schema.md`.

Default providers:

- Slack webhook for Hot Lead alerts.
- Gmail SMTP for auto-response emails.
- OpenAI-compatible API for AI scoring.
- Google Sheets for lead records and audit logs.

Alternative providers can be connected by replacing the Slack or Gmail nodes with Discord, Telegram, Resend, Brevo, HubSpot, or Pipedrive nodes.
