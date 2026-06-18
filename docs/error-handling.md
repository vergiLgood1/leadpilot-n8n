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
- AI provider failures and invalid AI JSON fall back to a conservative score when enough data exists.
- AI fallback responses return `accepted_with_warning` instead of pretending the entire workflow completed normally.
- Failed Slack or Gmail actions are logged to `Audit Logs`.
- No secrets are written to audit metadata.

Example AI warning response:

```json
{
  "status": "accepted_with_warning",
  "lead_id": "lead_...",
  "category": "Warm Lead",
  "score": 55,
  "message": "Lead saved, but one or more processing steps completed with warning.",
  "warning": {
    "stage": "ai_scoring",
    "status": 429,
    "code": "ERR_BAD_REQUEST",
    "message": "AI provider request failed"
  }
}
```

The workflow should only return `accepted` when the lead was processed without warnings.

## Recommended n8n Settings

- Enable workflow error notifications.
- Add a separate Error Trigger workflow for production.
- Use retry settings on HTTP Request nodes.
- Store failed execution data only as long as necessary for debugging.
