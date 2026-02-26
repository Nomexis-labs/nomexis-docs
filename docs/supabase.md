# Supabase Setup

## Core Tables

```sql
create table if not exists profiles (
  address text primary key,
  email text,
  login_method text,
  created_at timestamptz default now()
);

create table if not exists trade_stats (
  address text primary key references profiles(address),
  volume numeric default 0,
  pnl numeric default 0,
  points numeric default 0,
  referrals int default 0,
  last_trade_at timestamptz default now()
);
```

## Snapshot Table

```sql
create table if not exists leaderboard_snapshots (
  id uuid primary key default uuid_generate_v4(),
  captured_at timestamptz not null default now(),
  metric text not null,
  window text not null,
  rank int not null,
  address text not null,
  volume numeric,
  pnl numeric,
  points numeric,
  unique (captured_at, metric, window, address)
);

create index if not exists leaderboard_snapshots_metric_window_idx
  on leaderboard_snapshots(metric, window, captured_at desc);
```

Use this table to store daily/weekly leaderboard standings for marketing and
airdrop analysis. The Supabase Edge Function in `supabase/functions/snapshot`
can be scheduled (via the Supabase dashboard) to populate the table.

## Application Data Tables

Run `supabase/sql/app_data.sql` after the core schema to provision the
additional tables consumed by the web app APIs:

- `markets`, `market_stats`, `market_orderbooks`, `market_trades` capture live market data for the trading page.
- `portfolio_accounts` and related tables (`portfolio_balances`, `portfolio_positions`, `portfolio_trades`,
  `portfolio_orders`, `portfolio_funding_payments`, `portfolio_transfers`) back the portfolio dashboard.
- `referral_codes`, `referral_stats`, `referrals` provide aggregates and drill-downs for the referrals page.
- `platform_metrics` stores high-level landing page KPIs (TPS, total traders, fees, etc.).

Populate these tables from your ingestion pipelines (event ingestor, market
relays, or scheduled jobs) so the Next.js APIs have live data.

## Edge Function Deployment

1. Install Supabase CLI and log in.
2. From the repository root:

   ```bash
   supabase functions deploy snapshot
   supabase functions invoke snapshot --local
   ```

3. Set environment variables (`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`) in
   the Supabase dashboard under **Functions → snapshot → Settings**.
4. Schedule the function using Supabase cron (e.g., daily at 00:00 UTC) to keep
   `leaderboard_snapshots` fresh.

## Event Ingestion Worker

- See `services/event_ingestor` for a Python script that listens to
  `PositionChanged` events and updates `trade_stats` automatically. Customize
  the points formula to match your incentives.

## Dashboard Integration

- The FastAPI service under `services/leaderboard` reads from `trade_stats` to
  serve live leaderboards.
- The Next.js app (`apps/web`) fetches the API and displays rankings to users.
