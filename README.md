# nineloops for AI assistants

Connect [nineloops](https://nineloops.ae) to your AI assistant: ask about your team's tasks, projects, docs, chat and time in plain words, and (if you allow it) let the assistant add and update work for you.

The connector is a remote MCP server at `https://mcp.nineloops.ae/mcp`. You sign in to nineloops when you connect (OAuth), pick one workspace, and choose read-only or read and change. It can do only what you can do, and you can revoke it any time in nineloops under Settings, AI assistants.

## Install

- **Cursor / Grok Build**: install the `nineloops` plugin from the marketplace, or add `mcp.json` from this repo.
- **Gemini CLI**: `gemini extensions install https://github.com/publshr/nineloops-ai`, then `/mcp auth nineloops`.
- **Claude, ChatGPT, VS Code and any other MCP client**: see https://nineloops.ae/support/connect-ai-assistants

## Links

- Help: https://nineloops.ae/support/connect-ai-assistants
- Privacy: https://nineloops.ae/privacy
- Terms: https://nineloops.ae/terms
- Support: https://nineloops.ae/support
