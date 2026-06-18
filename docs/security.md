# Security

LeadPilot processes personal and business contact data. Treat it as sensitive.

## Rules

- Never commit real API keys, SMTP passwords, Slack webhook URLs, or Google credentials.
- Use n8n credentials or environment variables for secrets.
- Minimize raw payload retention if your compliance policy requires it.
- Do not send confidential internal notes to AI providers.
- Review AI-generated emails before enabling fully automatic sending in regulated industries.
- Restrict Google Sheet access to the sales and operations team.

## PII Notes

Lead data can include names, emails, company details, budget, and business pain points. If deployed for real users, document retention policies and deletion workflows.
