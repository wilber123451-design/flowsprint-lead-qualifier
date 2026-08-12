# FlowSprint Lead Intake Qualifier

An importable n8n workflow that receives a lead over HTTP, normalizes its data,
scores commercial fit from 0 to 100, and returns one of two explicit decisions:

- `qualified`: the lead includes the minimum required data and reaches 60 points.
- `manual_review`: information is missing or the opportunity needs a human decision.

The workflow contains seven nodes and no embedded credentials.

## Workflow

1. Receive a lead through a `POST` webhook.
2. Normalize contact, project, budget, timeline, and source fields.
3. Validate the minimum data required for automatic qualification.
4. Score the opportunity using transparent business rules.
5. Route the lead to either `qualified` or `manual_review`.
6. Return a structured JSON summary to the caller.

## Import into n8n

1. Open **Workflows > Import from File** in n8n.
2. Select `flowsprint-lead-qualifier.n8n.json`.
3. Open **Receive Lead** and copy its test webhook URL.
4. Run the workflow in test mode and send the payload below.

## Example payload

```json
{
  "name": "Ana Lopez",
  "email": "ana@example.com",
  "company": "Example Co",
  "phone": "+52 55 0000 0000",
  "project": "We need a launch page and an automated handoff for every qualified lead.",
  "budgetUsd": 800,
  "timelineDays": 10,
  "source": "landing-page"
}
```

This representative payload produces a score of 90/100 and follows the
`qualified` branch.

## Test from a terminal

```bash
curl -X POST "N8N_TEST_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana Lopez","email":"ana@example.com","company":"Example Co","project":"We need a launch page and an automated handoff for every qualified lead.","budgetUsd":800,"timelineDays":10}'
```

## Production extension

A client implementation can add Airtable, Google Sheets, a CRM, email or Slack
notifications, sales-owner assignment, deduplication, and automated follow-up.
Those connections should use the client's own n8n credentials and are
intentionally excluded from this credential-free sample.

Before production use, protect the webhook with authentication, validate rate
limits, and minimize any stored personal data.

## Related project

See the live FlowSprint offer at
https://flowsprint-pilot.empresasf0.chatgpt.site/ and its source at
https://github.com/wilber123451-design/flowsprint.
