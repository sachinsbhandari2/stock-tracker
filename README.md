# Stock Tracker

Type a stock ticker, see its price history, a chart, and key fundamentals.

**Live app:** https://stock-tracker-2.vercel.app/  
**Case study:** [My portfolio on Notion](https://sachinbhandari.notion.site/Sachin-Bhandari-Portfolio-3ea4119cebad8139bbbbe18b1dfa529d)

## Why I built it

Over the summer I checked the market every day. Once school started, I didn't. I wanted a quick way to type in a ticker and see how it's been moving without opening a bunch of tabs.

## What it does

Type a ticker (like `AAPL`) and the app:

1. Pulls about 100 trading days of real prices from a market data API, so there is a full chart on the first lookup
2. Saves each day (ticker, price, date) to a Postgres database
3. Shows the current price with a color-coded daily change, a fundamentals view (P/E, PEG, EPS, market cap, 52-week range), and a chart and table that switch together between 1 week and 1 month

A few things it does to stay honest and stay under the free API limit:

- A lookup checks the database first. If the ticker was already looked up today, it reuses that data instead of calling the API again
- If the API's daily limit is hit, it says so and shows whatever is already saved
- A bad ticker gets a clear "not found" message, and a closed market shows the last real trading day with its actual date
- It never shows made-up numbers. If the data isn't there, it says that

## How I built it

I scoped every version, made the product calls (what to cut from v1, how long to cache data, the default view), reviewed each plan before any code was written, and tested the live app myself. Claude Code wrote the app's code, directed through Cursor. The only code I wrote by hand is two SQL queries, a filtered count and a GROUP BY summary of every ticker in the database.

## Screenshot

![Stock Tracker screenshot](./screenshot.png)

## Tech stack

- [Next.js](https://nextjs.org) (App Router, TypeScript)
- [Alpha Vantage](https://www.alphavantage.co/) for live stock prices and
  company fundamentals
- [Supabase](https://supabase.com) (hosted Postgres) for storing price
  history, fundamentals, and API-call caching
- [Recharts](https://recharts.org) for the price chart
- [Tailwind CSS](https://tailwindcss.com), with a custom design system
  (color tokens, real light/dark theming)
- Deployed on [Vercel](https://vercel.com)

## Running it locally

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/sachinsbhandari2/stock-tracker.git
   cd stock-tracker
   npm install
   ```

2. Create a Supabase project and run this in its SQL editor to create the
   tables this app reads and writes:

   ```sql
   create table snapshots (
     id bigint generated always as identity primary key,
     ticker text not null,
     price numeric not null,
     date date not null,
     created_at timestamptz default now(),
     unique (ticker, date)
   );

   create table last_checked (
     ticker text primary key,
     checked_on date not null
   );

   create table company_overview (
     ticker text primary key,
     pe_ratio numeric,
     peg_ratio numeric,
     eps numeric,
     market_cap numeric,
     week_52_high numeric,
     week_52_low numeric,
     checked_on date not null
   );

   grant select, insert, update on public.snapshots to service_role;
   grant select, insert, update on public.last_checked to service_role;
   grant select, insert, update on public.company_overview to service_role;
   ```

3. Create a `.env.local` file in the project root with:

   ```
   ALPHA_VANTAGE_API_KEY=your_alpha_vantage_key
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
   ```

   Get a free Alpha Vantage key at
   [alphavantage.co/support/#api-key](https://www.alphavantage.co/support/#api-key),
   and find your Supabase values under Project Settings → API in your
   Supabase dashboard.

4. Start the dev server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) and look up a
   ticker.
