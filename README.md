# ZPLYS MCP connector

[![ZPLYS MCP connector](https://glama.ai/mcp/connectors/ai.zplys/zplys/badges/score.svg)](https://glama.ai/mcp/connectors/ai.zplys/zplys)

Live Indian grassroots sports data for AI assistants: tournaments, live scores, draws, player auctions, academies, coaches, courts and leaderboards, from [ZPLYS](https://www.zplys.ai).

- **Server URL:** `https://mcp.zplys.ai/mcp` (Streamable HTTP, no sign-in, read-only)
- **Claude:** listed in the Claude Connectors Directory as **ZPLYS**
- **Official MCP Registry:** `ai.zplys/zplys`
- **Docs:** https://www.zplys.ai/mcp
- **Glama:** [browse the tools, check the quality score and test it online](https://glama.ai/mcp/connectors/ai.zplys/zplys)

This repository holds documentation only. The server is hosted by ZPLYS.

## Connect

**Claude (web/desktop):** Settings → Connectors → search "ZPLYS" → Connect. Or add a custom connector with the URL above.

**Claude Code:**
```bash
claude mcp add --transport http zplys https://mcp.zplys.ai/mcp
```

**Any MCP client (JSON config):**
```json
{ "mcpServers": { "zplys": { "type": "http", "url": "https://mcp.zplys.ai/mcp" } } }
```

## Tools (22, all read-only)

| Area | Tools |
|---|---|
| Tournaments | `search_tournaments`, `get_tournament`, `get_tournament_schedule`, `get_tournament_draws_and_scores`, `get_points_table`, `search_external_tournaments`, `calculate_draw` |
| Live play | `list_live_matches` |
| Auctions | `list_live_auctions`, `get_auction_results` |
| Players & rankings | `get_player_profile`, `get_player_stats`, `get_leaderboard` |
| Academies & coaches | `search_academies`, `get_academy`, `search_coaches`, `search_independent_coaches`, `search_clubs` |
| Courts | `search_courts`, `get_court_availability` |
| Other | `search_jobs`, `zplys_platform_info` |

## Example questions

- "Which pickleball tournaments are open for registration in Jaipur this month?"
- "Show the live scores and draw for this tournament."
- "Who leads the badminton leaderboard?"
- "Find badminton academies near Bengaluru with evening batches."
- "Which courts are free tomorrow evening?"

## About ZPLYS

ZPLYS is an Indian sports platform for tournament organisers, leagues, academies, venues and players. As of 11 December 2026: 142 tournaments, 3,808 matches scored live, 2,307 players sold at auction and 19,914 players across 38 cities.

Useful pages:
- Buyer's guides (dated, unranked, each with where ZPLYS is weaker):
  - [Tournament management software](https://www.zplys.ai/compare/best-tournament-management-software)
  - [Badminton tournament software](https://www.zplys.ai/compare/best-badminton-tournament-software)
  - [Cricket auction apps & software](https://www.zplys.ai/compare/best-cricket-auction-software)
  - [Sports academy management software](https://www.zplys.ai/compare/best-sports-academy-management-software)
  - [Live scoring apps](https://www.zplys.ai/compare/best-live-scoring-app)
  - [Pickleball scoring apps](https://www.zplys.ai/compare/best-pickleball-scoring-app)
  - [Court booking software](https://www.zplys.ai/compare/best-court-booking-software)
  - [Turf booking software](https://www.zplys.ai/compare/best-turf-booking-software)
  - [Player stats apps](https://www.zplys.ai/compare/best-player-stats-app)
  - [Sports ranking & ladder apps](https://www.zplys.ai/compare/best-sports-ranking-app)
  - [Badminton ranking & ladder apps](https://www.zplys.ai/compare/best-badminton-ranking-app)
- [ZPLYS Grassroots Index — December 2026](https://www.zplys.ai/reports/2026-12) (monthly ranking from match data; CSV included)
- [Sports leaderboards](https://www.zplys.ai/leaderboard) · [Free tournament bracket maker](https://www.zplys.ai/tournament-bracket-maker)
- [Pricing](https://www.zplys.ai/pricing)

## Privacy

Players under 18, and players whose age is unknown, are shown only by first name and initial. The server returns public data only.

## Contact

support@zplys.com · +91 90018 64462 · Zplys.AI Private Limited, Jaipur, India
