# Modem for Cursor

Connects Cursor to [Modem](https://modem.dev), the developer CRM — ask the Modem Agent about customer signals from chat, issue trackers, and support inboxes, and update topics, people, and companies.

## Install

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=modem&config=eyJ1cmwiOiJodHRwczovL21jcC5tb2RlbS5kZXYvbWNwIn0%3D)

One click with the button above (Cursor 3.15.12 or newer), install from the Cursor Marketplace, or add the remote server directly (**Settings** → **Tools & MCP**) with URL `https://mcp.modem.dev/mcp`.

The first tool use opens a browser window to authorize with your Modem account (OAuth — no API key). Select your organization and approve the permissions on the consent screen.

## New to Modem?

Ask Cursor to set up Modem. The plugin's `modem-setup` skill has the agent follow [Modem's agent setup guide](https://modem.ai/docs/agent-setup): it installs the Modem CLI, signs you in to your organization, and connects your sources, asking you for each decision and browser approval. Passwords, tokens, and API keys go into Modem's pages in your browser, never into the chat.

## Tools

The plugin connects the hosted Modem MCP server. Its tools ask the Modem Agent about your customers and product, update topics, companies, and people, and manage automations; the server also serves its own skills and docs. Which tools you see depends on the permissions you approve. Writes act under your own role, and tools that overwrite or merge records are annotated destructive, so Cursor confirms them. The current list is in the [MCP tool reference](https://modem.ai/docs/api/mcp-tools).

Full documentation: https://modem.ai/docs/api/modem-mcp-server · Support: support@modem.dev
