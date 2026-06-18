# Architecture

LeadPilot is organized around one primary n8n workflow that receives an inbound lead, evaluates its quality, routes it to the correct business path, and records every important event.

## Flow

```text
Webhook Lead Intake
-> Normalize Payload
-> Validate Required Fields
-> Classify Email Domain
-> Check Duplicate Lead
-> Optional Enrichment
-> AI Scoring
-> Validate AI JSON
-> Route by Category
-> Store Lead
-> Notify Sales
-> Send Auto-Response
-> Write Audit Log
```

## Design Principles

- Keep secrets outside the workflow export.
- Store every processed lead and every processing error.
- Require structured AI JSON so downstream nodes can stay deterministic.
- Use provider-neutral HTTP integrations where possible.
- Make Slack and Gmail the default providers while documenting alternatives.
- Avoid blocking sales with Cold Leads.

## Production Boundaries

This repository is a template. A real deployment should add:

- Separate staging and production workflows.
- n8n credential rotation.
- CRM write-back.
- PII retention policy.
- Monitoring and alerting for failed workflow executions.
