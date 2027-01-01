---
name: book-sydney-harbour-cruise
description: Compare live Sydney Harbour sightseeing, lunch, sunset, dinner, Australia Day 26 Jan fireworks & Ferrython, Lunar New Year 6 Feb fireworks, Valentine's Day 14 Feb sunset & dinner cruises, family school-holiday outings, tall ship, jet boat, coastal/whale watching, and private boat charters by exact sailing date, AUD budget ceiling, group size (with child ages), and boarding wharf or precinct using Sydney Cruises' keyless MCP server.
---

# Book a Sydney Harbour Cruise

Use the keyless remote MCP server at `https://sydneycruises.co/api/mcp` (or `https://sydneycruises.co/api/mcp/claude` for canonical-only links) when helping a traveller pick a Sydney Harbour cruise or private yacht charter across 54 live-verified cruises.

## Key Sydney Harbour rules

1. **Always price the full group in AUD and respect budget caps.** Child age cutoffs vary by operator (some charge from age 3 or 4; some switch to adult fares at 12 or 15). Pass `adults`, `seniors`, `child_ages`, and optional `max_budget_aud` (`budget_per_person` for per-guest caps) to `search_sydney_cruises`.
2. **Filter by precinct or exact wharf.** Sydney cruises split across 11 wharves grouped into `circular_quay` (Wharf 6, Eastern Pontoon, MCA Steps, Man O' War Steps), `darling_harbour` (King Street Wharves 1/3/5/7/9, Aquarium Wharf, Cockle Bay), `campbells_cove` (The Rocks), and `rose_bay`. Pass `wharf_area` to `search_sydney_cruises` or `get_wharf_departures`.
3. **Use peak January & February occasion shortcuts.** Pass `occasion: "australia_day_fireworks"` (or `fireworks_only: true` on `2027-01-26`) for all 5 verified 26 Jan sailings (including Magistic BYO Day & Evening Spectator, Vagabond fireworks buffet, and Southern Swan tall ships) plus ferry closure windows (11:45 am-12:45 pm and 7 pm-10 pm). Call `compare_sydney_dinner_sunset_cruises` on `2027-02-06` (Lunar New Year & 9 pm Darling Harbour fireworks) or `2027-02-14` (Valentine's Day: sunset is 7:50 pm AEDT, harbour lights 8:16 pm, so 5 pm early dinners finish in daylight) for exact dusk overlap, drinks flip math, and guaranteed window-seat rules. Use `occasion: "family_school_holiday"` for kids & family passes and `occasion: "whale_coastal"` for January coastal cruises (humpback whales migrate mid-May to early November only).
4. **Private charters are priced flat per boat.** Call `find_private_sydney_charter` with `group_size` to compare per-boat AUD totals (from A$600 night / A$780 landmarks / A$950 sunset up to A$3,250 for 9 to 14 guests) and per-person splits.
5. **Return verified booking and comparison links.** Return `page_url` (or `booking_url` / `alt_sellers` on `/api/mcp`) from the tool response so the traveller can inspect live seats, exact ticket options, and verified AUD partner checkout on `sydneycruises.co`.
