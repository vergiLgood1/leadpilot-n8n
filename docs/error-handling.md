# Error Handling

Production automations should fail visibly and safely.

## Expected Failure Modes

- Missing required fields.
- Duplicate email.
- AI provider timeout.
- Invalid AI JSON.
- Slack webhook failure.
- Gmail SMTP failure.
- Google Sheets write failure.

## Handling Strategy

- Invalid leads are rejected with a clear webhook response.
- Duplicate leads are logged and do not trigger urgent notification.
- Invalid AI JSON falls back to a conservative Warm Lead classification when enough data exists.
- Failed Slack or Gmail actions are logged to `Audit Logs`.
- No secrets are written to audit metadata.

## Recommended n8n Settings

- Enable workflow error notifications.
- Add a separate Error Trigger workflow for production.
- Use retry settings on HTTP Request nodes.
- Store failed execution data only as long as necessary for debugging.
