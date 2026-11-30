# Amoeba AI plugin for Claude

Ask Claude how your business is going and get the answer from [Amoeba AI](https://app.amoebai.com), in Amoeba's own numbers and wording.

The plugin connects Claude to your Amoeba organization and teaches it how that organization is laid out, so it can answer questions about departments, teams, spaces and explorations without guessing. It also hands over a department's Executive Brief: the verdict, the numbers that moved and the decisions waiting for approval.

You need an Amoeba AI account. Claude sees what that account can see in Amoeba and nothing else.

## What to ask

- "How is Marketing doing?"
- "Which Marketing spaces are declining?"
- "What has Amoeba analyzed about churn?"
- "Show me the Marketing brief."
- "What do I need to approve this week?"
- "Give me the brief as text for Slack."

The first time you ask, Claude offers the Amoeba connector. Connect it and sign in with your Amoeba account.

## What is in it

- **The Amoeba connector** (`.mcp.json`): a remote MCP server at `https://app.amoebai.com/apiv1/mcp`, behind an OAuth sign-in with your Amoeba account.
- **The `amoeba` skill**: how the hierarchy works, what the trend values mean, and which tool to call for which question.
- **The `department-brief` skill**: how to fetch a department's latest Executive Brief, present it, and turn it into text for Slack or a checklist. Amoeba writes the brief; the skill only reads it.

## What it does with your data

- Every tool is read-only. The plugin never writes to your Amoeba organization.
- It talks to one server, the Amoeba connector above, and sends it only what a tool call needs: an id, a search text or a question.
- It has no hooks, commands, scripts or binaries. Nothing runs on your computer, and the plugin reads no files or credentials from it.

## Installing from this repository

In Claude Code:

```bash
claude plugin marketplace add AmoebAI/amoeba-claude-plugin
claude plugin install amoeba@amoebai
```

In claude.ai, see [the repository's README](https://github.com/AmoebAI/amoeba-claude-plugin#adding-the-marketplace).
