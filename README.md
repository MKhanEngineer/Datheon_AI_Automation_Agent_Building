# Datheon AI Automation & Agent Building

This repository contains projects completed during the **Datheon AI Automation & Agent Building** internship. Each task folder includes its exported Make.com workflow JSON, documentation, and screenshots.

## Projects

### Task 1: AI-Powered Lead Routing Automation
Automates lead intake, AI-based qualification, lead storage, and team notification.

- **Tools:** Make.com, Google Gemini, Google Sheets, Slack
- **Workflow:** Webhook → Gemini AI → Google Sheets → Slack
- **Documentation:** [Task 1 README](Task-1-Lead-Routing/README.md)
- **Blueprint:** [Task 1 scenario-blueprint.json](Task-1-Lead-Routing/scenario-blueprint.json)

![Datheon Task 1 - Gemini Lead Qualification Workflow](Task-1-Lead-Routing/images/task-1-workflow.png)

Watch the workflow demonstration: [LinkedIn – Task 1 Demo](https://lnkd.in/p/dbQQdWFR)

### Task 2: Customer Support Email Triage
Automates Gmail support triage by classifying emails with Gemini, grounding replies with a Google Sheets FAQ knowledge base, creating Gmail drafts for review, and applying category labels.

- **Tools:** Make.com, Gmail, Google Sheets, Google Gemini
- **Workflow:** Gmail (Watch new emails) → Google Sheets (Read FAQs) → Aggregator → Gemini (Classify + draft reply) → Gmail (Create draft) → Gmail label routing
- **Documentation:** [Task 2 README](Task-2-Customer-Support-Email-Triage/README.md)
- **Blueprint:** [Task 2 scenario-blueprint.json](Task-2-Customer-Support-Email-Triage/scenario-blueprint.json)

![Task 2 - Customer Support Email Triage Workflow](Task-2-Customer-Support-Email-Triage/screenshots/task-2-workflow.png)

**Note:** Task 2 creates Gmail drafts for human review and does not automatically send emails.

## Repository Structure

- `Task-1-Lead-Routing/` — Task 1 documentation, workflow blueprint, and screenshots
- `Task-2-Customer-Support-Email-Triage/` — Task 2 documentation, workflow blueprint, and screenshots

---

**Internship:** Datheon AI Automation & Agent Building  
**Developer:** Muhammad Khan
