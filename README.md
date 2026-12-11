# Gmail Automation: AI Email Triage and Reply Drafts

> An n8n workflow that watches your Gmail inbox, uses AI to decide which emails need a personal reply, and writes a draft response for those, leaving the final review and sending to you.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-inbox%20%26%20drafts-EA4335?logo=gmail&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?logo=googlegemini&logoColor=white)

---

## Table of Contents

1. [Overview](#overview)
2. [How It Works](#how-it-works)
3. [Architecture](#architecture)
4. [Tech Stack](#tech-stack)
5. [Classification Rules](#classification-rules)
6. [Reply Rules](#reply-rules)
7. [Getting Started](#getting-started)
8. [Project Structure](#project-structure)
9. [Design Decisions](#design-decisions)
10. [Limitations](#limitations)
11. [Future Improvements](#future-improvements)

---

## Overview

Most of an inbox is noise: promotions, newsletters, receipts and automated alerts. Buried inside it are a few messages from real people who are waiting for an answer. This workflow separates the two. It reads every new email, decides whether a real person needs a reply, and for those emails it prepares a ready-to-edit **draft** in the same Gmail thread.

The workflow **never sends anything**. It only creates drafts, so you stay in control of what goes out under your name.

## How It Works

1. **Gmail Trigger** checks for new emails every minute.
2. **Assess if message needs a reply** (Gemini + structured output) classifies the email and returns `{ "needs_reply": true/false, "reason": "..." }`.
3. **If node** checks `needs_reply`.
   - **False:** the workflow ends (No Operation).
   - **True:** continue to the next step.
4. **Generate email reply** (Gemini) writes a short, polite reply based on the sender, subject and full email body.
5. **Create a draft** (Gmail) saves the reply as a draft in the original thread, addressed to the sender with a `Re:` subject.

## Architecture

```mermaid
flowchart TD
    A[Gmail Trigger<br/>new email, polled every minute] --> B[Classifier<br/>Gemini + Structured Output Parser]
    B --> C{needs_reply?}
    C -->|false| D[No Operation<br/>promotions, newsletters, alerts]
    C -->|true| E[Reply generator<br/>Gemini, temperature 0.6]
    E --> F[Gmail: Create a draft<br/>in the same thread]
    G[Gemini Chat Model] -.-> B
    H[Gemini Chat Model 1] -.-> E
```

| Layer | Node | Responsibility |
|---|---|---|
| **Trigger** | Gmail Trigger | Detects new incoming emails |
| **Classification** | Basic LLM Chain + Structured Output Parser | Decides whether a human reply is needed and returns a reason |
| **Decision** | If | Routes emails that need a reply onward |
| **Generation** | Basic LLM Chain (second Gemini model) | Writes the reply text |
| **Delivery** | Gmail (*Create a draft*) | Saves the draft in the original thread |

## Tech Stack

| Category | Tool |
|---|---|
| Automation platform | n8n |
| Email | Gmail (OAuth2): trigger and draft creation |
| AI model | Google Gemini via the n8n LangChain LLM Chain |
| Output handling | n8n Structured Output Parser (JSON schema) |

## Classification Rules

The classifier is instructed to mark an email as **not needing a reply** (`needs_reply: false`) when it is:

- a promotion or marketing email
- a newsletter
- a receipt
- an automated notification or security alert
- a social media notification
- anything from a no-reply address

It marks `needs_reply: true` **only** when a real person is asking a question, requesting something, or expecting a response.

## Reply Rules

The reply generator is instructed to:

- use a polite, clear, professional tone
- keep replies to 2 to 5 sentences unless the email needs more
- answer the questions asked, and say "I'll get back to you" instead of guessing
- never invent facts, dates, prices or commitments
- start with a greeting and end with a sign-off
- output only the email body (no subject line, no explanations, no placeholders)

## Getting Started

### Prerequisites
- An n8n instance (cloud or self-hosted)
- A Gmail account
- A Google Gemini API key

### Setup

1. **Import the workflow.** In n8n choose *Workflows → Import from file* and select [`workflow/Gmail_automation.json`](workflow/Gmail_automation.json).
2. **Connect credentials.** Attach:
   - *Gmail OAuth2* to the **Gmail Trigger** and **Create a draft** nodes
   - *Google Gemini (PaLM) API* to both **Google Gemini Chat Model** nodes
3. **Set your name.** In the **Generate email reply** node, replace `YOUR_NAME` in the prompt with the name you want the replies signed with.
4. **Test.** Send yourself a test email that asks a question, run the workflow, and check your Gmail **Drafts** folder. Then send a promotional-style email to check that it is skipped.
5. **Activate** the workflow when you are happy with the results.

> The exported file contains no credentials, so you must connect your own after importing.

## Project Structure

```
gmail-automation/
├── workflow/
│   └── Gmail_automation.json   # n8n workflow export
└── README.md
```

## Design Decisions

- **Draft, never send.** Using Gmail's draft feature keeps a human in the loop, which matters when an AI is writing on your behalf.
- **Two-step AI design.** A cheap yes/no classification runs first, so the more expensive reply generation only runs on emails that matter.
- **Structured output.** The classifier returns validated JSON (`needs_reply`, `reason`), so the If node can branch reliably instead of parsing free text.
- **Different settings per task.** The reply generator uses a higher temperature (0.6) for more natural phrasing, while classification uses the default settings.
- **Guardrails in the prompt.** The reply prompt forbids invented facts and tells the model to defer when it lacks information.
- **Retries on AI steps.** Both AI nodes are set to retry on failure to handle temporary API errors.
- **Same-thread drafts.** The draft uses the original thread ID and a `Re:` subject, so it appears as a natural reply.

## Limitations

- The classifier reads only the email **snippet** (a short preview), so an email whose key request appears later in the body may be misclassified.
- The workflow checks **every** new email, so each promotion still uses an AI call before being skipped.
- It sorts emails into two groups (needs a reply or not). It does not label or categorise by type, such as spam or promotions.
- The `reason` returned by the classifier is not stored or used after the decision.
- Drafts are generic and have no knowledge of your calendar, past conversations or business details.
- There is no duplicate protection, and no handling for attachments.
- Polling every minute uses many workflow executions on busy inboxes.

## Future Improvements

1. Apply Gmail **labels** (for example *Needs Reply*, *Promotions*) so the inbox sorts itself.
2. Send the full email body to the classifier instead of the snippet.
3. Add a pre-filter (for example, skip `no-reply` senders) before calling the AI.
4. Give the reply generator context, such as a knowledge base, FAQs or calendar availability.
5. Add a notification (Telegram or Slack) when an important draft is ready.
6. Log classifications to a Google Sheet to review accuracy over time.
