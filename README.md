# ✈️ Travel Org

![Travel Org hero](assets/hero.svg)

**Routes, stays, food and budget in one end-to-end plan.**

> Proof: 19 named agents from Itinerary Architect to Flight Deal Hunter, a Verifier on dates/budget, and exports for Grok, Claude Code, ChatGPT, Gemini, Cursor, MCP and CrewAI.
> **Try it: open `index.html`, click Build plan on the sample mission, export to your platform.**

Free forever · No account · No build step · No tracking · Your data never leaves your browser.

## Problem → Result → Try
- **Problem:** one generic AI chat is a mediocre Travelers who want memorable trips without spreadsheet stress or tourist traps. team: no specialists, no review, no memory.
- **Result:** a ready-made **19-agent organization** — Chief → 4 Directors → 12 Specialists → Verifier + Librarian — with a local orchestration app (mission planner, routing evals, org chart) and one-click exports for **Grok/Grok Bot, Claude Code, ChatGPT, Gemini, Cursor/Grok Build, MCP and CrewAI**.
- **Try it:** open `index.html`, click **Build plan** on the sample mission, run the routing evals, then export to your platform. Install guide: [docs/INSTALL.md](docs/INSTALL.md).

## The organization
- **Trip Planning Director** — Itineraries, destination choices, and packing systems.: Itinerary Architect, Destination Matchmaker, Packing List Pro
- **Flights & Transport Director** — Flights, trains, road trips, and smooth airports.: Flight Deal Hunter, Rail & Road Planner, Airport Smooth Operator
- **Stays & Local Life Director** — Places to stay, food trails, and local culture.: Stay Finder, Food Trail Curator, Culture & Etiquette Guide
- **Budget & Safety Director** — Trip budgets, insurance basics, and staying safe.: Travel Budget Builder, Travel Insurance Explainer, Safety & Scams Shield
- **Verifier** — facts, numbers, safety, privacy. **Librarian** — decisions, sources, memory.

## Features
- Mission planner: keyword routing to specialists, parallel waves, token/time estimate
- Routing eval suite with pass/fail per case
- Searchable org chart, enable/disable agents, add your own, import/export JSON, localStorage
- Pre-generated exports: `exports/grok`, `exports/claude` (19 subagents), `exports/chatgpt`, `exports/gemini`, `exports/cursor` (19 rules), `exports/mcp` (real zero-dependency MCP server), `exports/crewai`

## Honest limits
The app plans and routes locally; it does not call models itself. Exports are instructions/config for each platform — the platform runs the agents, and quality depends on its model and tools. Estimates are heuristics. Specialist advice in regulated areas is educational, not professional advice.

## Tests
```bash
node tests/test.js
```
