title=OpenWork
tags=ai, tool, llm, coding agent
summary=The desktop app that lets you use 50+ LLMs, bring your own keys, and share your setups seamlessly with your team; the open source alternative to Claude Cowork/Codex (desktop app).
~~~~~~

[Website](https://openworklabs.com/) | [Source](https://github.com/different-ai/openwork)

OpenWork is the free, open-source alternative to Claude Cowork and Codex: a desktop app for macOS, Windows, and Linux where AI agents do real work on your own files. It is built on [OpenCode](https://opencode.ai/), works with any model — 50+ providers, your own API keys, or local models via Ollama — and lets teams share skills and MCP servers.

Add one OpenWork MCP to Codex, Claude Code, Cursor, or another compatible agent and reuse the same skills, MCPs, and connected services across your tools, teammates, and machines. Create something once, share it with coworkers or friends, or keep it for yourself.

The desktop app is there when you want a dedicated workspace, but it is not required. You can use OpenWork from the agent you already have. For larger organizations, the admin interface lets you publish capabilities, manage access, and configure shared or per-user connections.

## Install with your AI agent

Already use an AI agent? Copy this prompt and paste it into Claude Code, Cursor, Codex, ChatGPT, or any agent that can run commands on your computer.

```
Install OpenWork on my computer, set up my first workspace, and open it ready to use. Follow the steps in https://openworklabs.com/start.md?v=hero
```

1.  Installs OpenWork
2.  Creates your workspace
3.  Opens it ready to run

### OpenCode

Add this to `opencode.json`:

{
  "mcp": {
    "openwork": {
      "type": "remote",
      "enabled": true,
      "url": "https://api.openworklabs.com/mcp/agent",
      "oauth": {}
    }
  }
}

