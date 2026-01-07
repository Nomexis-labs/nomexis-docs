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