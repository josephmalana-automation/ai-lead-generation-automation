# Workflow Architecture

## 1. Overview

The AI Lead Qualification System is an automated lead management workflow built using n8n, Claude AI, webhooks, and Google Sheets.

It processes incoming prospects, checks for duplicate submissions, evaluates buying intent, classifies leads, and triggers appropriate sales notifications and follow-up emails.

## 2. System Architecture

### Input Layer
- Webhook receives incoming lead information.
- Manual trigger supports workflow execution and testing.
- Edit Fields organizes incoming lead data.

### Duplicate Detection
- Google Sheets searches for an existing lead using email.
- IF node checks whether the email already exists.
- Duplicate submissions are identified and generate an alert.
- New leads proceed to AI qualification.

### AI Processing
- Claude AI analyzes the lead's interest, message, budget, and timeline.
- The AI assigns a lead score and qualification.
- JavaScript parses the AI-generated JSON response.

### Lead Classification

| Qualification | Score | Priority |
|---|---:|---|
| HOT | 80–100 | HIGH |
| WARM | 50–79 | MEDIUM |
| COLD | 1–49 | LOW |
| INSUFFICIENT DATA | 0 | REVIEW |

### Conditional Routing
- HOT leads enter the high-priority sales path.
- WARM leads enter the follow-up path.
- Other classifications currently enter the COLD path.

### Data Storage
- Google Sheets stores lead information.
- Existing records can be updated using email matching.
- New lead records are appended to the spreadsheet.

### Email Notifications
- HOT leads trigger immediate sales alerts.
- WARM leads trigger notification and a scheduled follow-up.
- COLD leads trigger a nurture notification and follow-up.
- Duplicate submissions trigger a duplicate alert.

## 3. Technology Stack

- n8n — Workflow orchestration
- Claude AI — Lead qualification and reasoning
- JavaScript — AI response parsing
- Webhooks — Incoming lead integration
- Google Sheets — Lead storage
- SMTP — Automated email notifications

## 4. Business Value

This automation helps businesses:

- Reduce manual lead processing.
- Identify high-intent prospects.
- Organize sales priorities.
- Detect duplicate submissions.
- Improve lead response consistency.
- Automate repetitive follow-up tasks.

## 5. Current Limitations and Future Improvements

- Add a dedicated review branch for INSUFFICIENT DATA leads.
- Improve error handling for invalid AI responses.
- Separate manual test input from webhook input.
- Add execution monitoring and failure notifications.
- Introduce more advanced lead scoring and reporting.

## 6. Project Status

Portfolio project under active development.

The workflow is provided as a sanitized JSON export. Users must configure their own API credentials, Google Sheets access, and SMTP settings before execution.
