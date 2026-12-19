# Slop Games MCP server

Publish and sell indie games on [Slop Games](https://getslopgames.com/) from Claude Code, Codex, Cursor, Claude.ai, ChatGPT or any tool that supports remote MCP servers.

Slop Games is an online store for small indie games, made by UNIT09. Developers publish browser and desktop games (Windows, macOS, Linux) for free and keep 70% of each sale. AI-made games are welcome, and AI disclosure isn't required.

This repository holds the listing files for the hosted MCP server. The server itself runs at Slop Games; there is nothing to install.

## Server address

```
https://getslopgames.com/mcp
```

Transport: Streamable HTTP. Sign-in: OAuth. When your tool connects, you sign in to Slop Games and choose what it may do and which games it can reach.

## Connect

**Claude Code**

```
claude mcp add --transport http slop-games https://getslopgames.com/mcp
```

**Claude.ai or ChatGPT:** add a custom connector with the address above.

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "slop-games": {
      "url": "https://getslopgames.com/mcp"
    }
  }
}
```

## What your AI tool can do

- Create a game and practice on a sandbox game
- Upload builds and demos, and set the launch file
- Edit the store page, media and price draft
- Run internal, closed and open tests, and read tester feedback
- Send a version for review and release it, now or on a date
- Read sales, traffic, player reviews and events, and manage webhooks

## You approve what goes public

Anything public or hard to undo (creating a game, publishing the store page or a price, sending a version for review, releasing, posting an announcement, replying to a review, deleting a game) returns a confirmation link. Nothing happens until you approve it in Slop Games, with the exact details in front of you. To stop an app, remove it under AI tools in your developer dashboard.

## Docs

- AI tools and API: https://getslopgames.com/developer/api
- Developer docs: https://getslopgames.com/developer/docs
- Pricing for developers: https://getslopgames.com/developer/docs/pricing
- llms.txt: https://getslopgames.com/llms.txt
- REST API (OpenAPI): https://getslopgames.com/api/v1/openapi.json

## Contact

rnd@unit09.app
