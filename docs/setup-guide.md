# Setup Guide

## 1. Import Workflow

Open n8n and import one workflow:

```text
workflows/leadpilot.production.json
```

Use this file for self-hosted n8n with environment variables.

For n8n Cloud, import:

```text
workflows/leadpilot.n8n-cloud.json
```

The n8n Cloud version does not require server environment variables. It uses placeholders that you replace directly in the imported workflow.

## 2. Create Google Sheets Database

Create a spreadsheet with two sheets:

- `Leads`
- `Audit Logs`

Use the columns in `docs/google-sheets-schema.md`.

## 3. Configure Credentials

Create or connect these credentials in n8n:

- Google Sheets OAuth credential.
- Gmail SMTP credential or Gmail OAuth credential.
- Slack OAuth credential if you want native Slack Hot Lead alerts.
- OpenAI credential for the native OpenAI node.

## 4. Configure n8n Cloud Placeholders

Skip this section if you use the self-hosted workflow with `.env` variables.

In `workflows/leadpilot.n8n-cloud.json`, replace these values after import:

| Placeholder | Where | Replace With |
| --- | --- | --- |
| `REPLACE_WITH_GOOGLE_SHEET_ID` | Google Sheets nodes | Your spreadsheet ID. |
| `REPLACE_WITH_OPENAI_API_KEY` | `HTTP Request - AI Lead Scoring` | Your OpenAI-compatible API key. |
| `REPLACE_WITH_SLACK_WEBHOOK_URL` | `Slack - Notify Hot Lead` | Your Slack incoming webhook URL. |
| `REPLACE_WITH_SENDER_EMAIL` | `Email - Gmail Auto Response` | The Gmail address used for sending. |
| `REPLACE_WITH_REPLY_TO_EMAIL` | `Email - Gmail Auto Response` | The sales reply-to inbox. |

The n8n Cloud workflow uses these default values:

```text
OpenAI node: @n8n/n8n-nodes-langchain.openAi
OpenAI model: gpt-4o-mini
Leads sheet: Leads
Audit sheet: Audit Logs
Hot Lead threshold: 80
Warm Lead threshold: 50
```

## 5. Configure AI Node

Default endpoint:

```text
POST https://api.openai.com/v1/chat/completions
```

Required headers:

```text
Authorization: Bearer {{$env.OPENAI_API_KEY}}
Content-Type: application/json
```

For n8n Cloud, replace the placeholder header value with:

```text
Authorization: Bearer your-api-key
```

## 6. Configure Slack

For the native Slack node, create a Slack OAuth credential in n8n and choose the target channel in `Slack - Notify Hot Lead`.

If Slack is not configured yet, keep the Slack node disabled and route Hot Leads directly to Google Sheets so the intake workflow can still run.

Only Hot Leads should notify Slack by default.

## 7. Configure Gmail

For Gmail SMTP, create an app password and store it in n8n credentials. Use a shared sales inbox when possible.

## 8. Test Webhook

Send `examples/hot-lead.json` to the webhook URL. Confirm:

- Lead is saved in Google Sheets.
- AI score is generated.
- Hot Lead alert appears in Slack.
- Gmail auto-response is sent.
- Audit row is created.

## 9. Production Hardening

- Add a dedicated Error Trigger workflow.
- Restrict webhook access if needed.
- Add rate limiting before public launch.
- Use staging and production copies of the workflow.
- Monitor failed executions daily.
