# Setup & Safety Notes

## Setup Overview

This project was configured as an n8n AI agent with Gmail tools connected to the user's account.

A typical setup includes:

1. Create an n8n workflow.
2. Add and configure an AI Agent node.
3. Connect the selected chat model or language model.
4. Connect Gmail credentials using n8n's credential flow.
5. Enable only the Gmail operations required by the agent, such as searching, reading, and creating drafts.
6. Add the agent instructions from [AGENT_PROMPT.md](./AGENT_PROMPT.md).
7. Test read-only actions first, then test draft creation with a non-sensitive example.
8. Confirm that sending and other mailbox-changing operations are gated by explicit approval.

The exact node names and configuration may vary by n8n version and workflow design.

## Recommended Permission Approach

- Grant only the Gmail permissions needed for the configured tasks.
- Avoid broad mailbox permissions when narrower scopes are sufficient.
- Keep credentials inside n8n's credential manager.
- Never paste OAuth tokens, API keys, passwords, or private webhook URLs into prompts or source files.
- Do not export credentials with a workflow.
- If sharing an n8n workflow, sanitize it and verify that no personal data or credential references are exposed.

## Human Approval Policy

| Action | Required behavior |
|---|---|
| Search and read emails | Allowed for the user's request |
| Summarize and classify | Allowed using retrieved content |
| Suggest a reply | Show suggestion; do not send |
| Create a draft | Only when explicitly requested |
| Send an email | Show exact message and obtain final approval |
| Delete an email | Never permanently delete |
| Change labels, archive, or mark read | Ask before acting |

## Before Publishing

- Remove personal email content from screenshots and examples.
- Remove credentials and private webhook URLs.
- Do not upload raw workflow exports until they have been checked for secrets and personal data.
- Use sample or fictional email data in demonstrations.
