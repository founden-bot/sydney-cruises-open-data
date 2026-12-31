---
name: sydney-cruises
description: Compare 53 live Sydney Harbour cruises, lunch and sunset dinners, Australia Day (26 Jan) fireworks, Jan 1-2 recovery sailings, school-holiday outings, cruise-ship port-call matches, wheelchair boarding audits, private boat charters, and 11 boarding wharves in AUD via the keyless Sydney Cruises MCP server.
---

# Sydney Cruises MCP Skill

Use the `sydney-cruises` MCP server (`https://sydneycruises.co/api/mcp`) whenever a user asks for Sydney Harbour cruises, lunch or sunset dinner cruises, Australia Day (26 Jan) or New Year's Day sailings, school-holiday family outings, whale watching or January coastal cruises, Circular Quay vs Darling Harbour wharves, cruise ship port-call timing (OPT or White Bay), pre-show Opera House cruises, wheelchair-accessible boats, or private harbour charters.

## Tool Selection

- **General Sydney Harbour cruise search** (`search_sydney_cruises`): filter 53 verified cruises by `date` (`YYYY-MM-DD`), `adults`, `seniors`, `ages`, `kind` (`Sightseeing`, `Lunch`, `Sunset`, `Dinner`, `Private`, `Jet boat`, `Whale`, `Vivid`), `wharf`, `precinct` (`circular-quay` or `darling-harbour`), `budget_max_aud`, and `occasion` (`australia-day`, `new-years-day`, `jan-2-reopening`, `sunset-dinner`, `school-holidays`, `whale-or-coastal`, `private-charter`).
- **Single cruise detail & ticket options** (`get_cruise_details`): retrieve live AUD totals, departure/return times, inclusions, and check-in wharves for one cruise slug.
- **Sunset, dinner & lunch true all-in comparison** (`compare_sydney_dinner_sunset_cruises`, `compare_sydney_lunch_dinner_cruises`): compute exact astronomical Sydney sunset/dusk (AEDT/AEST), drinks packages, guaranteed window surcharges, and Vegan/GF/Halal policies.
- **Holiday & seasonal peaks** (`get_sydney_holiday_cruises`, `compare_sydney_whale_and_coastal_cruises`): Australia Day 26 Jan fireworks vs dining-only split, Jan 1-2 recovery sailings, Vivid Sydney, and May-Nov whale season vs Jan coastal cruises.
- **Private boat charters & group math** (`find_private_sydney_charter`): flat per-boat AUD totals vs shared tickets for 2 to 14 guests.
- **Families, ferries & wharves** (`compare_sydney_family_outings`, `compare_sydney_ferry_vs_cruise`, `get_wharf_departures`, `compare_sydney_operators`).
- **Logistics & accessibility** (`match_port_call_cruises`, `check_preshow_sydney_cruises`, `check_wheelchair_sydney_cruises`, `plan_sydney_arrival_day_cruise`, `plan_sydney_checkout_day_cruise`).

## Rules

- Always state fares in Australian dollars (AUD) for the exact party size and Sydney local time (Australia/Sydney).
- Include the returned `sydneycruises.co` comparison link and booking link so the user can verify live seats and book directly.
