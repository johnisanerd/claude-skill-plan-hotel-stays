# claude-skill-plan-hotel-stays

A [Claude and agent skill](https://agentskills.io/specification) that plans hotel stays for a trip: it gathers the trip details, prices hotels and vacation rentals across your dates, respects a rewards program, and returns a ranked comparison plus an email-ready price table. Powered by the [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it one or more destinations, travel dates, party size, a budget, and an optional hotel loyalty program. It runs the searches, flags sold-out dates and offers to widen to a nearby city, normalizes per-night versus total price, can price specific Airbnb listings, and outputs a Markdown and an email-ready HTML price table with booking links.

## Install

```bash
npx skills add johnisanerd/claude-skill-plan-hotel-stays
```

The skill lives in the `apify-plan-hotel-stays/` folder.

## Powered by

- Actor: [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-plan-a-trip](https://github.com/johnisanerd/claude-skill-plan-a-trip)
