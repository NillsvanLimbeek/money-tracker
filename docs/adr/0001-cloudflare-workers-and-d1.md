# Cloudflare Workers and D1 for hosting and data

The backend runs as a Hono app on Cloudflare Workers, with data in Cloudflare D1 (SQLite). We wanted a free tier with no cold starts and as few moving parts as possible. D1 is a native Workers binding, so it needs no connection string or pooler, and compute and database come from one provider.

## Considered Options

- **Neon (Postgres)**: used at first. On Workers it needed Cloudflare Hyperdrive as a connection layer, an extra piece that D1 removes.
- **Fly.io / Railway**: no ongoing free tier any more.
- **Render**: free, but cold starts on a traditional Node server.

## Consequences

D1 is SQLite, not Postgres: there is no decimal type (amounts are stored as integer cents), no `timestamptz` (dates are ISO text) and at most 100 bound parameters per statement, so inserts and updates run in chunks.
