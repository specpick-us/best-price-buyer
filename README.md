# best-price-buyer

Buy the right thing at the best price, from your AI assistant. Three skills:

| Skill | What it does | Needs |
|---|---|---|
| **spec-checklist** | The specs that matter for your use, what to look for in each, how listings dress them up, and what to ignore | Nothing |
| **model-shortlist** | Three to five models that meet the checklist, each with its trade-off and what to confirm before buying | Nothing |
| **live-prices** | Current listings from Google Shopping, Amazon and Walmart, ranked against your needs and budget | [SpecPick](https://specpick.us/?utm_source=github&utm_medium=readme&utm_campaign=best-price-buyer) on your iPhone, no account |

<!-- The 20-second demo video goes here once it is recorded. -->

Try it with:

- "What should I look for in a quiet desk fan for a small bedroom?"
- "Shortlist robot vacuums for a flat with two cats and rugs."
- "Find the cheapest 2-slice toaster with at least 4 stars that arrives by Friday."

## Install

**Claude Code**

```
/plugin marketplace add specpick-us/best-price-buyer
/plugin install best-price-buyer@specpick
```

**Codex, Cursor, GitHub Copilot and other agents that read skills**

```
npx skills add specpick-us/best-price-buyer
```

**Gemini CLI**

```
gemini extensions install https://github.com/specpick-us/best-price-buyer
```

**Claude on the web, desktop or iPhone:** [add SpecPick as a connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SpecPick&connectorUrl=https%3A%2F%2Fspecpick.us%2Fv2%2Fmcp), then ask for something to buy. Steps: [specpick.us/claude](https://specpick.us/claude?utm_source=github&utm_medium=readme&utm_campaign=best-price-buyer).

**ChatGPT:** [specpick.us/chatgpt](https://specpick.us/chatgpt?utm_source=github&utm_medium=readme&utm_campaign=best-price-buyer).

The plugin installs add the SpecPick connector (`https://specpick.us/v2/mcp`) for you. With `npx skills add`, add that address as a remote MCP server in your agent if you want live-prices.

## How live-prices works

1. Your assistant shows a **Search in SpecPick** link.
2. You open it on your iPhone. [SpecPick](https://apps.apple.com/app/id6839472623) (1.1 or later) reads the result pages of Google Shopping, Amazon and Walmart in its own store tabs, sends the listings back and returns you to the chat.
3. Your assistant compares them with what you asked for and gives its picks, each with a link that opens the listing in its store's tab.

SpecPick never buys anything, has no affiliate links and takes no paid placement. Listings a store itself marks as sponsored are labeled Sponsored. The connector needs no account or sign-in. SpecPick's server holds a search and its listings for 30 minutes so your assistant can read them, then deletes them. Store addresses stay on your phone. Details: [privacy policy](https://specpick.us/privacy).

## Our own promotion in answers

SpecPick's makers wrote these skills, and they point you to SpecPick. When spec-checklist or model-shortlist finish, they offer live-prices once, in one line, and stop if you say no. live-prices runs on SpecPick, our iPhone app, which is free on the App Store. When SpecPick is missing, live-prices tells you how to add it.

## Files

| Path | Read by |
|---|---|
| `skills/<skill>/SKILL.md` | Every agent that reads [Agent Skills](https://agentskills.io) |
| `.claude-plugin/` and `.mcp.json` | Claude Code and Claude's plugin directory |
| `plugin.json` and `mcp.json` | [Agent Plugins](https://agent-plugins.org) clients |
| `gemini-extension.json` | Gemini CLI |

## Support

support@specpick.us. Made by OSHER MEVIN, INC. MIT license.
