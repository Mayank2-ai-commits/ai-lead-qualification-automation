# AI Lead Qualification & Follow-up Automation

An AI-powered lead management automation system built using **n8n, OpenAI, JavaScript, and Google Sheets**.

The system receives incoming leads, validates their information, analyzes their potential using AI, assigns a qualification score, and organizes the results for follow-up.

## Project Overview

Businesses often receive leads from different sources and spend time manually reviewing, prioritizing, and organizing them.

This project automates important parts of that process using an n8n workflow integrated with AI and Google Sheets.

### Key Features

- Webhook-based lead intake
- Lead data validation and normalization
- Duplicate lead checking
- AI-powered lead analysis and scoring
- Automatic HOT, WARM, and COLD categorization
- Google Sheets integration for lead storage
- Follow-up preparation and internal notifications
- Error handling and workflow logging

## How It Works

1. **Lead Intake:** Receives lead information through a webhook.
2. **Validation:** Checks and normalizes incoming lead data.
3. **Duplicate Checking:** Checks whether the lead already exists.
4. **Lead Enrichment:** Processes available lead information.
5. **AI Analysis:** Uses OpenAI to evaluate the lead.
6. **Lead Scoring:** Assigns a score based on the qualification criteria.
7. **Categorization:** Classifies the lead based on its score.
8. **Data Storage:** Saves lead information and analysis results in Google Sheets.
9. **Follow-up Preparation:** Prepares follow-up drafts and internal alerts.

## Lead Scoring System

| Category | Score |
|---|---:|
| HOT | 75–100 |
| WARM | 40–74 |
| COLD | 0–39 |
| INVALID | Invalid or incomplete information |

## Technology Stack

- **Automation:** n8n
- **AI:** OpenAI API
- **Programming:** JavaScript
- **Database / Storage:** Google Sheets
- **Communication:** Gmail
- **Integration:** REST APIs and Webhooks
- **Data Format:** JSON

## Testing & Results

A total of 9 test scenarios were performed.

- 7 test scenarios passed.
- 2 invalid-lead scenarios returned HTTP 500 instead of the expected HTTP 400 response.

These issues are documented as known limitations and require further improvement.

## Current Limitations

- Webhook authentication still needs implementation.
- Invalid-lead HTTP response handling needs improvement.
- Error-handler failure scenarios need further testing.
- Follow-up emails require human approval.

## Repository Contents

| File | Description |
|---|---|
| `ai-lead-qualification-automation-public.json` | Sanitized n8n workflow export |
| `project-documentation.pdf` | Project documentation |
| `Lead Qualification.xlsx` | Sample lead data |
| `Screenshot...png` | Workflow screenshots |

## Future Improvements

- Implement secure webhook authentication.
- Improve invalid-input response handling.
- Add more robust error recovery.
- Improve lead enrichment.
- Add analytics and reporting dashboards.
- Expand automated follow-up capabilities.

## Author

**Mayank Panchal**  
Aspiring AI Automation Developer  
Ahmedabad, Gujarat, India

[GitHub Profile](https://github.com/Mayank2-ai-commits)
