# Task 2: Customer Support Email Triage

## Project Overview

This project automates customer support email triage using Make.com, Gmail, Google Sheets, and Google Gemini. The workflow monitors new Gmail messages, classifies each request, drafts a grounded reply using an FAQ knowledge base, and applies the correct Gmail label for follow-up.

## Problem Being Solved

Support inboxes can mix urgent issues, billing questions, general inquiries, and complaints. Manual triage slows response time and increases the risk of inconsistent handling. This workflow reduces manual sorting by classifying incoming emails and preparing a review-ready draft response.

## Tools and Technologies

- **Make.com:** Orchestrates the automation scenario.
- **Gmail (Google Email):** Watches new inbox emails, creates reply drafts, and updates message labels.
- **Google Sheets:** Stores the Customer Support FAQ knowledge base used for grounded replies.
- **Google Gemini (`gemini-2.5-flash`):** Classifies the email and drafts a reply in a controlled format.

## Workflow Architecture

`Gmail (Watch new emails) → Google Sheets (Read FAQs) → Aggregator (Combine FAQ rows) → Gemini (Classify + draft reply) → Gmail (Create draft) → Router/If-Else (Apply category label)`

## Step-by-Step Workflow Explanation

1. **Watch new Gmail emails:** The Gmail trigger watches the inbox for new emails (up to 10 per run) using a Gmail search filter that excludes promotions, social, updates, forums, and common no-reply senders.
2. **Read Customer Support FAQs:** The workflow reads rows from the `Customer Support FAQs` Google Sheet (`FAQs` tab, range `A1:D100`, headers included).
3. **Combine FAQ rows into one knowledge base:** A Basic Aggregator combines FAQ rows (category, question, answer, keywords) into a single array for the AI prompt.
4. **Classify email and draft a reply with Gemini:** Gemini receives the email subject, sender, full text body, and FAQ knowledge base, then returns a structured result.
5. **Create reply draft for review:** Gmail creates a draft reply in the same thread (`Re: <original subject>`) addressed to the original sender.
6. **Choose the correct Gmail category:** An If/Else router checks the Gemini result and applies the matching Gmail label.

## AI Email Classification

Gemini is instructed to treat email content as untrusted customer input and to use only the provided FAQ knowledge base. It must return this exact format:

```text
Category: [category]
Urgency: [level]
Sentiment: [word]
Reply:
[reply text]
```

## Intent, Sentiment, and Priority Detection

- **Category (intent routing):** `Urgent Tickets`, `Billing`, `General Inquiry`, or `Complaints`.
- **Urgency (priority):** `High`, `Medium`, or `Low`.
- **Sentiment:** One-word sentiment value.
- **Routing rules (from workflow):**
  - `Urgent Tickets`: urgent service failure, account access problem, security concern, or time-sensitive issue.
  - `Billing`: invoices, payments, charges, subscriptions, or refunds.
  - `Complaints`: dissatisfaction or poor service that is not urgent.
  - `General Inquiry`: other questions.

## Google Sheets FAQ Integration

The workflow reads FAQ data from Google Sheets and aggregates it before prompting Gemini. The prompt instructs Gemini to use relevant FAQ information only, avoid inventing policies/details/refund approvals/promises, and state that the support team will review and follow up when no FAQ answers the question.

## Gmail Draft Creation

The workflow creates a Gmail draft reply (not a sent email). The draft:

- Uses the original thread.
- Uses subject `Re: <original subject>`.
- Is addressed to the original sender.
- Uses the `Reply:` section from Gemini's structured output as the draft content.

## Gmail Label Organization

Based on the Gemini category, the workflow applies one Gmail label:

- `Urgent Tickets` → `Apply Urgent Tickets label`
- `Billing` → `Apply Billing label`
- `General Inquiry` → `Apply General Inquiry label`
- Fallback/else branch → `Apply Complaints label`

## Testing and Results

- The Make.com scenario blueprint was exported (`scenario-blueprint.json`) and is included in this folder.
- A workflow screenshot was captured and included below.
- The workflow logic is verified from the exported blueprint: Gmail watch → FAQ lookup → FAQ aggregation → Gemini classification/draft → Gmail draft creation → label routing.
- No live execution logs or sent-email outcomes are claimed in this README beyond the exported workflow and captured screenshot.

## Screenshots

### Complete Workflow

![Task 2 - Customer Support Email Triage Workflow](screenshots/task-2-workflow.png)

## Important Note

**Emails are created as drafts for human review and are NOT automatically sent.**

## Learning Outcomes

- Built an AI-assisted email triage workflow with human-in-the-loop drafting.
- Used a Google Sheets FAQ knowledge base to ground AI replies.
- Designed structured AI output for deterministic routing.
- Applied Gmail label automation for support categorization.
- Practiced safe workflow design by avoiding automatic email sending.
