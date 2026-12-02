# Pegasus4i readiness check for IBM i agents

From Pegasus4i. Free to use.

Before an AI agent touches an IBM i system of record, four things have to be true: data stays inside its boundary, every actor is named, every change can be undone, and every decision traces back to a person. This plugin checks them.

## What it does

Ask Claude something like "Is our IBM i ready for AI agents?" or "Run an agent-readiness check on our IBM i," and it walks you through:

1. **Security baseline**: system values, public authority, profiles anyone can use, shares and server limits.
2. **The four gates**: boundary (exit points, open doors, outbound paths), named accountability (agent profiles), rollback (journaling), and trace to a human (auditing).
3. **Portability snapshot**: whether the tools you depend on keep your rules and data in your own Db2 and source.

You get a plain-language report: a verdict, PASS / FAIL / QUESTION per area, the evidence, a one-line fix for each gap, and the questions to take to your administrator.

## Read-only by design

Every query is a SELECT against IBM i SQL services. The plugin never changes objects, authorities, system values or servers, and it never asks for a password. By default it hands the queries to your administrator to run.

## What leaves your machine

Nothing goes to Pegasus4i. The plugin makes no network calls of its own. The queries run on your IBM i, by your administrator or over a read-only connection you choose, and the results you share stay in your Claude conversation. Those results describe your system's security, so leave out customer data and passwords, and follow your own policy on what may go to an AI tool.

## Requirements

A current IBM i release and Technology Refresh gives the fullest coverage. SQL services vary by release and Technology Refresh; the plugin asks for yours and reports any query that your release doesn't support.

## More

Want to read the reasoning behind the checks? Pegasus4i's published guides are at https://pegasus4i.ai, and any MCP client can read them at https://workspace.pegasus4i.ai/mcp (read-only, no sign-in).

The check shows where the gaps are. Closing them, governing agents at run time, and overseeing IBM i and your agents through one lens is what OneLens4i from Pegasus4i covers: https://pegasus4i.ai
