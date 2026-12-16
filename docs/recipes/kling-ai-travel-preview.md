# Recipe: plan a trip with Agent Flights, preview it with Kling AI

Connect two remote MCP servers to the same agent: Agent Flights finds the cheapest dated fares, and Kling AI turns the destination into a moodboard image or a short preview clip.

## What you get

- Cheapest dated fares for a route from Agent Flights: `cheapest`, `cheapestSensible` and `fastest`, each with its `bookingLink`.
- A moodboard image or a short preview clip of the destination from Kling AI.

## Connect both servers

| | Agent Flights | Kling AI |
| --- | --- | --- |
| Endpoint | `https://lowest.flights/mcp` | `https://kling.ai/mcp/plugin` |
| Transport | Streamable HTTP | Streamable HTTP |
| Auth | None, no sign-in | Per-user OAuth 2.1 with Dynamic Client Registration and PKCE S256. No API key. Each user signs in with their own Kling Global account at https://kling.ai |

### mcpServers config

```json
{
  "mcpServers": {
    "agent-flights": { "url": "https://lowest.flights/mcp" },
    "kling": { "url": "https://kling.ai/mcp/plugin" }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http agent-flights https://lowest.flights/mcp
claude mcp add --transport http kling https://kling.ai/mcp/plugin
```

Then sign in to Kling via OAuth when prompted. Agent Flights needs no sign-in.

Kling setup guide and repos: https://kling.ai/app/mcp/guide , https://github.com/klingai-tech/claude-plugin , https://github.com/klingai-tech/skills

Agent Flights docs: https://lowest.flights/agents.md

## Example prompt

> "Find the cheapest Abidjan to Zanzibar round trip in February, then make a 5-second preview clip of Stone Town at sunset"

## Flow

1. Agent Flights `search_flights` for the route and dates. Use `find_cheapest_dates` when the dates are flexible within a month. If the result has `status: "partial"`, poll `get_search_results` with the `searchId` instead of searching again.
2. Answer with `cheapest`, `cheapestSensible` and `fastest`, and pass each offer's `bookingLink` unchanged.
3. Kling `who_am_i` first, to read the live supported models and parameter rules (`text_to_image`, `image_to_video`, `text_to_video`).
4. Kling `query_membership_and_credits` to show the balance and tier. Confirm the prompt and settings with the user before spending credits.
5. Submit once with `text_to_video` or `text_to_image`, keep the returned `generationId`, and poll `query_tasks` until it is `COMPLETED`.

## Notes

- Agent Flights is free. `register_agent` gives an optional key for higher limits.
- Kling generation spends the user's own Kling credits.
- Never auto-retry a failed Kling submit.
- Kling result links in `works[]` are temporary and expire, so save or share them soon.
