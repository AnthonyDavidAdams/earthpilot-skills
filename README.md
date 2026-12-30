# EarthPilot skills

Skills we use in our own builds, free to use and change. A skill is a folder of instructions a coding agent loads and follows.

Part of [EarthPilot](https://earthpilot.ai). More at [earthpilot.ai/skills](https://earthpilot.ai/skills).

## Skills

| Skill | What it does |
|---|---|
| [add-mcp-connector](add-mcp-connector/) | Adds an MCP connector to an existing product so its users can reach it from Claude, ChatGPT, Cursor and Copilot. Asks 13 onboarding questions, writes a one-page brief, then builds, tests and documents the connector inside your codebase. [Why we do this in every build.](https://earthpilot.ai/skills/add-mcp-connector) |
| [add-agentic-chat](add-agentic-chat/) | Adds an in-app AI chat that knows the page the user is on, can do what that user can do through real tools, and logs features, bugs and insights for you. Asks 13 onboarding questions, writes a one-page brief, then builds it inside your codebase. [Why we give everything a chat.](https://earthpilot.ai/skills/add-agentic-chat) |

## Install

Copy a skill's folder into your Claude skills directory:

```bash
git clone https://github.com/AnthonyDavidAdams/earthpilot-skills.git
```

```bash
cp -R earthpilot-skills/add-mcp-connector ~/.claude/skills/
```

Then open your project in Claude Code and say: `add an MCP connector to this product`. For the chat skill, copy `add-agentic-chat` the same way and say: `add an agentic chat to this product`.

To use a skill in one project only, copy it to `.claude/skills/` inside that project. Any coding agent that reads Markdown can follow the files directly.

## Want a hand?

- Build it with us at the weekly [Singularity Playground](https://playground.earthpilot.co/join), Wednesdays at 11am Eastern.
- Or have us build it: support@earthpilot.ai

## License

MIT. See [LICENSE](LICENSE).
