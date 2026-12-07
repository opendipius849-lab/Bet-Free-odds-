# Bet Odds Draft

Black-themed sports odds comparison dashboard with:
- Sport list fetched from The Odds API
- Searchable sport and event filters
- Regional bookmaker odds comparison (UK, EU, AU, US)
- H2H, spread and totals markets
- Best available decimal price per outcome
- Movement arrows based on snapshots captured by this app
- PostgreSQL persistence when DATABASE_URL is configured

## Important free-tier limits

The Odds API's published free tier currently includes 500 credits/month, all sports, most bookmakers and markets, but excludes its historical-odds endpoint. This app stores its own snapshots when users refresh odds, so movement is only available after the site has captured at least two snapshots for the same event/bookmaker/market/outcome. A refresh consumes API credits. Do not auto-refresh aggressively.

This is not a feed of literally every bookmaker worldwide: coverage depends on the sport, market and region returned by the data provider. No odds are fabricated when the provider key is missing.

## Run locally

1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and set `ODDS_API_KEY`.
4. Set `DATABASE_URL` to a PostgreSQL database if you want movement history to persist.
5. Run `npm start`.
6. Open `http://localhost:3000`.

The server does not load `.env` automatically. For local use, set environment variables in your shell or add `dotenv` and `require("dotenv").config()` if desired. On Render, set `ODDS_API_KEY` in Environment and attach PostgreSQL using the included `render.yaml`.

## Deploy to Render

1. Push this folder to a new GitHub repository.
2. In Render, choose **New > Blueprint** and connect the repository.
3. Render reads `render.yaml` and creates the web service.
4. Add `ODDS_API_KEY` in the web service environment. Add `DATABASE_URL` using your PostgreSQL connection string if you want persistent movement history (you can use the PostgreSQL database already attached to your project).
5. Deploy. Without `DATABASE_URL`, the app runs with temporary in-memory movement snapshots that reset when the server restarts.

## Provider

The Odds API: https://the-odds-api.com/
Keep your key on the server. Never put it in `public/index.html`.

## Before public launch

- Check The Odds API's current display, caching, attribution and redistribution terms for your intended use.
- Check local gambling, advertising and age restrictions for each country you serve.
- Add privacy/terms pages, monitoring, rate limiting and user protections before commercial use.
- Odds are informational, can change quickly, and do not guarantee outcomes.
