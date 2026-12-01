# AI Lead Qualification & Follow-up Automation

An AI-powered lead qualification system built using n8n,
OpenAI and Google Sheets.

## Project Overview

This project automates lead validation, enrichment,
AI-based scoring, categorization and follow-up preparation.

## Technologies Used

- n8n
- OpenAI API
- JavaScript
- Google Sheets
- Gmail
- REST APIs and Webhooks

## Workflow

1. Receive lead information through a webhook.
2. Validate and normalize lead data.
3. Check for duplicate leads.
4. Enrich lead information.
5. Analyze and score leads using AI.
6. Store results in Google Sheets.
7. Categorize leads as HOT, WARM or COLD.
8. Prepare follow-up drafts and internal alerts.

## Lead Categories

- HOT: 75–100
- WARM: 40–74
- COLD: 0–39
- INVALID: Invalid or incomplete input.

## Testing

Nine test scenarios were performed.
Seven passed, while two invalid-lead tests
returned HTTP 500 instead of the expected HTTP 400.

These issues are documented and remain under investigation.

## Current Limitations

- Webhook authentication needs implementation.
- Invalid-lead HTTP responses need fixing.
- Error-handler failure testing is pending.
- Follow-up emails require human approval.

## Documentation

See the documentation folder for the full project report.

## Author

Mayank Panchal
AI Automation Developer
Ahmedabad, India
