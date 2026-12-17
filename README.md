# Dev Herald

Cursor Marketplace plugin for [Dev Herald](https://dev-herald.com). It connects Cursor to the hosted Dev Herald MCP server. This repository does not contain the Dev Herald application.

## Install from the Cursor Marketplace

1. Open the Cursor Marketplace.
2. Search for **Dev Herald**.
3. Install the plugin.
4. When Cursor connects, sign in to Dev Herald and approve **one workspace**.

After that, the server is available in chats where MCP is enabled. If you belong to more than one workspace, the consent screen asks which organization to use. With one workspace, that workspace is selected automatically.

To switch workspaces later, remove the server and install it again, then pick a different organization.

Manual setup for the same server, including other editors, is documented at [dev-herald.com/docs/mcp](https://dev-herald.com/docs/mcp).

## What the MCP does

The server is hosted at `https://dev-herald.com/api/mcp`. It speaks Streamable HTTP and signs you in with OAuth 2.1. Project API keys are not used.

In the workspace you authorize, an agent can:

- Find, list, and read health reports: CVEs, unused code, bundle metrics, and related CI signals
- List generated release notes for a project
- Read the pull request standards saved for a project
- List projects in that workspace
- List, read, create, and update initiatives on those projects

Reading reports, notes, standards, projects, and initiatives does not change saved data. Creating an initiative adds one. Updating an initiative replaces its saved definition.

You need a Dev Herald account. Health-report questions need health reports running in CI. Creating or updating an initiative needs a project in the authorized workspace.

Example prompts:

- “What CVEs are open on our web app?”
- “Show unused dependencies from the latest health run for the API service.”
- “Which bundle routes regressed since the last report?”
- “Summarize health findings across our projects in this workspace.”
- “Show the latest release notes for the API service.”
- “What pull request title rules does the web app use?”
- “List the projects in this workspace.”
- “Create an initiative on the web app to track remaining Emotion usages, targeting zero.”
- “Update the Emotion initiative on the web app so the remaining-occurrences target is zero.”

## Plugin contents

```text
.cursor-plugin/plugin.json   Plugin manifest
.mcp.json                    Hosted MCP server URL
assets/logo.png              Marketplace logo
```

`.cursor-plugin/plugin.json` sets `mcpServers` to `.mcp.json` so Cursor loads that file.
