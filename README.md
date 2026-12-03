# AI Email Management Agent 📧

An AI-powered email assistant built with **n8n** and connected to **Gmail**. It helps review incoming emails, summarize messages, classify them, identify urgent items, suggest replies, and prepare Gmail drafts when requested.

> **Project status:** Tested prototype  
> **Workflow platform:** n8n  
> **Email integration:** Gmail

## Project Overview

Managing a busy inbox can involve repetitive tasks such as checking unread messages, finding important emails, sorting promotional messages, and writing routine replies. This agent is designed to reduce that manual effort while keeping the user in control of mailbox actions.

## Key Features

- **Email summaries:** Summarizes new and unread emails in a concise format.
- **Email categorization:** Classifies messages as Important, Work, Promotional, Personal, or Spam.
- **Urgency detection:** Highlights messages that may need timely attention and explains why.
- **Reply suggestions:** Drafts context-aware, professional reply suggestions.
- **Gmail draft creation:** Creates a Gmail draft when the user explicitly requests one.
- **Email search:** Finds messages using criteria such as unread status, category, sender, or date range.

## Tools & Concepts

- n8n workflow automation
- AI agent configuration and prompting
- Gmail integration and email search
- Prompt engineering
- Human approval and action safeguards

## How It Works

1. The user asks a question or gives an email-management instruction.
2. The agent interprets the request and searches Gmail using its configured Gmail tools.
3. Relevant email content is reviewed and summarized or classified.
4. The agent identifies messages that may be urgent and suggests suitable replies where useful.
5. When asked, the agent prepares a Gmail draft for the user to review.

The exact workflow nodes, model, and credential configuration depend on the n8n instance used to run the agent.

## Safety & Privacy

- Never send an email without explicit user approval.
- Show the proposed message and obtain final confirmation before sending.
- Never permanently delete emails.
- Never disclose confidential email information to unauthorized people.
- Ask before any mailbox-changing action unless the user has explicitly requested that specific action.
- Use the minimum Gmail permissions required.
- Do not commit API keys, OAuth tokens, passwords, private webhook URLs, credential exports, or real email contents to this repository.

## Test Scenarios

The prototype was tested with requests to:
- Find marketing emails received in the last 120 days.
- Summarize the five most recent unread emails.
- Find important emails received in the last 10 days.
- Prepare a professional Google Meet meeting-request email for 6 December.

For the meeting-request scenario, the agent should prepare a draft and show it to the user. It must not send the email until the user has reviewed the exact recipient, date, message, and explicitly approved sending.

See [TEST_CASES.md](./TEST_CASES.md) for the test checklist.

## Limitations

- This repository documents a tested prototype; it does not include a live hosted n8n service.
- Results depend on Gmail permissions, workflow configuration, and the connected AI model.
- AI classifications, urgency assessments, summaries, and reply suggestions may be imperfect and should be reviewed.
- No credentials or private mailbox data are included.

## Possible Future Improvements

- Add configurable Gmail labels for each category.
- Add sender-based and keyword-based priority rules.
- Add scheduled inbox summaries.
- Improve duplicate-thread handling and long-conversation summaries.
- Add execution logs and error notifications.
- Export and document a sanitized n8n workflow.

## Author

**Radhika Barot**  
B.Sc. Information Technology | AI & Automation Enthusiast

---

*Built as a practical project to explore AI agents, Gmail integration, and workflow automation.*
