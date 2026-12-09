# Datheon AI Automation & Agent Building

This repository contains my projects completed during the Datheon AI Automation & Agent Building internship.

## Task 1: AI-Powered Lead Routing Automation

### Project Overview

This project automates the process of receiving, qualifying, and managing business leads using AI and automation tools.

### Tools Used

- **Make.com:** Connects and manages the automation workflow.
- **Google Gemini:** Analyzes and qualifies incoming leads.
- **Google Sheets:** Stores lead information and qualification results.
- **Slack:** Sends notifications about new leads.

### How It Works

1. A webhook receives lead information.
2. Google Gemini analyzes the lead based on the available information.
3. The lead information and analysis are saved in Google Sheets.
4. A notification is sent to Slack.

### Workflow

Webhook → Gemini AI → Google Sheets → Slack

### Workflow Screenshot

![Datheon Task 1 - Gemini Lead Qualification Workflow](images/task-1-workflow.png)

Watch the workflow demonstration: [LinkedIn – Task 1 Demo](https://lnkd.in/p/dbQQdWFR)

### Testing

The workflow was tested using Hoppscotch by sending sample lead information through HTTP POST requests.

### Project File

- `scenario-blueprint.json` — Exported Make.com scenario blueprint containing the automation workflow.

---

**Internship:** Datheon AI Automation & Agent Building  
**Developer:** Muhammad Khan