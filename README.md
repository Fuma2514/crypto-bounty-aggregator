# Crypto Bounty Aggregator

Single-file static page listing crypto bug bounties, audit contests,
hackathons and dev bounties. No tracking, no JS frameworks.

**Live:** https://fuma2514.github.io/crypto-bounty-aggregator/

Open `index.html` in a browser, or serve it with any static host.

> Data snapshot is from 3 Dec 2026 — re-verify every listing on its platform before acting. Fresher curated data: [awesome-live-bounty](https://github.com/Fuma2514/awesome-live-bounty).

## Data freshness

- **Refreshed 3 Dec 2026.** 5 new listings verified that day:
  Chainlink (Immunefi, up to $3,000,000 — checked live on the Immunefi
  page, KYC/KYB before payout, PoC required), Scroll ($1,000,000),
  Moonwell ($250,000), Satlayer ($200,000), Puffer ($100,000).
  The four Sherlock programs were verified from secondary sources —
  Sherlock was migrating until 3 Dec 12:00 UTC, so re-verify their max
  and scope on Sherlock after the migration.
- **Older listings were scanned 7–8 Nov 2026 and were NOT re-verified
  on 3 Dec**, except for their deadlines: Plether (ended 16 Nov),
  PayPal AI Hackathon (ended 12 Nov) and NEAR Hackathon 2026
  (ended 14 Nov) are now marked not-live. Rolling listings from
  November may have changed — always verify status on the platform
  before submitting.
- Isobath was not added as a clickable listing: it was reported
  (X @useisobath, 2 Dec 2026) to pay USDC within hours for fixed bugs,
  but no stable program URL was verified, so it is a lead to check,
  not a confirmed listing.

## How to update

1. Edit the `DATA` array in `index.html` — one object per listing:
   `n` (name), `cat`, `plat`, `rew` (number, USD), `rews` (display
   reward), `kyc` (true/false), `dead`, `live` (1 = urgent/live,
   0 = not), `url` (official program page), `note`, `d` (scan date
   `YYYY-MM-DD`).
2. Set `live: 0` for anything past its deadline. Never claim a
   listing is live unless you checked the program page that day.
3. Update the dates in the leadbox, the footer, and the `stamp`
   JS line (`Last data refresh: ...`).
4. Commit with a message like `data: refresh listings to YYYY-MM-DD`.

## Disclaimer

Listings are research notes, not guarantees. Programs change, pause,
migrate and close. Always verify scope, reward, KYC and deadline on
the official platform before doing any testing or submitting.
Testing must stay inside each program's rules — local forks only
where the program requires it.

## Hire

Need a scraper, automation script, or bounty-triage tool like this? Fixed price from $35: https://github.com/Fuma2514#hire
