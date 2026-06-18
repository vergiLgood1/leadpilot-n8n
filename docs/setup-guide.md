# Setup Guide

## 1. Import Workflow

Open n8n and import:

```text
workflows/leadpilot.production.json
```

## 2. Create Google Sheets Database

Create a spreadsheet with two sheets:

- `Leads`
- `Audit Logs`

Use the columns in `docs/google-sheets-schema.md`.

## 3. Configure Credentials

Create or connect these credentials in n8n:

- Google Sheets OAuth credential.
- Gmail SMTP credential or Gmail OAuth credential.
- Slack incoming webhook URL.
- OpenAI-compatible API key.

## 4. Configure AI Node

Default endpoint:

```text
POST https://api.openai.com/v1/chat/completions
```

Required headers:

```text
Authorization: Bearer {{$env.OPENAI_API_KEY}}
Content-Type: application/json
```

## 5. Configure Slack

Create an incoming webhook in Slack and store the URL in n8n credentials or `SLACK_WEBHOOK_URL`.

Only Hot Leads should notify Slack by default.

## 6. Configure Gmail

For Gmail SMTP, create an app password and store it in n8n credentials. Use a shared sales inbox when possible.

## 7. Test Webhook

Send `examples/hot-lead.json` to the webhook URL. Confirm:

- Lead is saved in Google Sheets.
- AI score is generated.
- Hot Lead alert appears in Slack.
- Gmail auto-response is sent.
- Audit row is created.

## 8. Production Hardening

- Add a dedicated Error Trigger workflow.
- Restrict webhook access if needed.
- Add rate limiting before public launch.
- Use staging and production copies of the workflow.
- Monitor failed executions daily.
