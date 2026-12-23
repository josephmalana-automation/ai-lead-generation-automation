# AI Lead Generation & Qualification Automation

**An AI-powered lead management system built with n8n, Claude AI, JavaScript, and Google Sheets.**

Automating lead intake, duplicate detection, AI-powered qualification, conditional routing, and sales follow-ups.

---

## Project Overview

This project demonstrates an end-to-end lead qualification automation system designed to help businesses process incoming prospects, identify high-intent buyers, and organize leads according to their sales priority.

The system uses AI to evaluate lead information and automatically routes prospects into appropriate sales and follow-up workflows.

## Workflow Architecture

![Workflow Overview](screenshots/workflow-overview.png)

## Project Demo

Watch the complete demonstration of the AI Lead Generation & Qualification Automation system.

[▶ Watch the Project Demo](https://youtu.be/99Tn6-q8Ngo)

The demonstration covers:

- Automated lead intake through webhooks.
- AI-powered lead qualification using Claude.
- HOT, WARM, and COLD lead classification.
- Conditional workflow routing.
- Google Sheets integration.
- Automated email notifications.

## Key Features

- **Automated Lead Intake** — Receives incoming leads through webhooks.
- **Duplicate Detection** — Checks existing records using email addresses.
- **AI Lead Qualification** — Uses Claude AI to evaluate buying intent.
- **Lead Classification** — Categorizes prospects as HOT, WARM, or COLD.
- **Conditional Routing** — Directs leads into appropriate workflows.
- **Google Sheets Integration** — Stores and tracks lead information.
- **Automated Notifications** — Sends email alerts based on lead priority.
- **Scheduled Follow-ups** — Uses wait nodes to manage follow-up timing.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Claude AI | AI-powered lead qualification |
| JavaScript | Data processing and response parsing |
| Webhooks | Incoming lead integration |
| Google Sheets | Lead database and tracking |
| SMTP | Email notifications |

## Successful Workflow Execution

The following execution demonstrates a lead successfully passing through AI qualification, HOT lead routing, Google Sheets storage, and email notification.

![Successful Execution](screenshots/successful-execution.webp)

## Google Sheets Output

The automation stores lead information and classification results in Google Sheets.

![Google Sheets Output](screenshots/google-sheets-output.png)

## Lead Classification

| Category | Priority | Lead Status |
|---|---|---|
| HOT | HIGH | Ready for Sales |
| WARM | MEDIUM | Follow-up Required |
| COLD | LOW | Nurture Required |

## Repository Structure

```text
ai-lead-generation-automation/
│
├── workflow/
│   └── lead-generation-workflow-public.json
│
├── documentation/
│   └── workflow-architecture.md
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── successful-execution.webp
│   └── google-sheets-output.png
│
├── sample-data/
│   └── sample-leads.csv
│
└── README.md
```

## Setup Instructions

1. Download the sanitized n8n workflow JSON.
2. Import the workflow into your n8n instance.
3. Configure your own Claude API credentials.
4. Connect your Google Sheets account.
5. Configure your SMTP credentials.
6. Update the spreadsheet references and workflow settings.
7. Test using the provided sample lead data.
8. Activate the workflow after validating its execution.

## Future Improvements

- Dedicated review branch for insufficient lead information.
- Improved error handling and execution monitoring.
- Advanced lead scoring.
- CRM integration.
- AI-powered sales analytics.
- Multi-channel follow-up automation.

## Project Status

Portfolio project — implemented and undergoing continuous improvement.

## Author

**Joseph Malana**

AI Automation & Agent Specialist | AI Video Production

[GitHub Profile](https://github.com/josephmalana-automation)
