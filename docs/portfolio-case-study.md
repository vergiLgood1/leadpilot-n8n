# Portfolio Case Study

## Project

LeadPilot n8n: AI-Powered Lead Scoring and Auto-Responder

## Problem

Inbound B2B leads often sit in form tools or spreadsheets for hours before sales teams review them. High-intent prospects are mixed with low-quality submissions, causing slow response times and inefficient sales follow-up.

## Solution

I built a production-ready n8n automation that captures inbound leads, validates and deduplicates them, scores them with AI, routes Hot Leads to Slack, sends personalized Gmail responses, and logs every processed lead in Google Sheets.

## Tools

- n8n
- OpenAI-compatible AI API
- Google Sheets
- Slack Webhooks
- Gmail SMTP
- JSON-based prompt engineering

## Workflow Summary

```text
Lead Form -> Webhook -> Validation -> AI Scoring -> Routing -> Slack/Gmail/Sheets
```

## Business Impact

- Reduced lead response time from 24 hours to under 2 minutes.
- Automated manual lead qualification.
- Prioritized Hot Leads for instant sales follow-up.
- Created a reusable system that can connect to CRM, enrichment APIs, and marketing tools.

## Demo Script

1. Submit a Hot Lead payload through the webhook.
2. Show n8n execution path and AI scoring output.
3. Show the new row in Google Sheets.
4. Show Slack Hot Lead alert.
5. Show Gmail auto-response.
6. Repeat with Warm and Cold payloads to demonstrate routing.

## Future Improvements

- HubSpot or Pipedrive sync.
- Clearbit, Apollo, or Hunter enrichment.
- Approval gate before sending AI-generated emails.
- Weekly sales performance digest.
- Conversion tracking dashboard.
