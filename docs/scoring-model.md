# Scoring Model

LeadPilot scores inbound leads from 1 to 100.

## Categories

| Category | Range | Meaning |
| --- | ---: | --- |
| Hot Lead | 80-100 | Strong fit, high urgency, clear budget, and likely decision maker. |
| Warm Lead | 50-79 | Good fit but missing urgency, budget, or decision authority. |
| Cold Lead | 0-49 | Low fit, unclear intent, low budget, or weak business context. |

## Criteria

| Criterion | Max Points |
| --- | ---: |
| Budget fit | 25 |
| Timeline urgency | 20 |
| Decision maker fit | 20 |
| Company fit | 20 |
| Pain point clarity | 15 |

## Deterministic Signals

The workflow also derives helper signals before AI scoring:

- Business email vs free email.
- Completeness of required fields.
- Role keywords such as Founder, CEO, Head of Sales, VP Sales, Marketing Manager, or Revenue Operations.
- Timeline urgency such as this week, within 30 days, or this quarter.
- Budget keywords or numeric budget ranges.

AI can use these signals, but the final response must remain valid JSON.
