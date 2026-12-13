# Free AI Quota Radar

Free AI credits and free tiers, each checked against its official source
page — with the fine print shown, not hidden.

**Live site:** https://dewitt12138.github.io/free-ai-quota-radar/

## Why this exists

Developers keep chasing "free AI" offers that turn out to be expired,
card-gated, region-locked, or quietly retired. Marketing pages rarely say so.
Free AI Quota Radar lists free AI credits and free tiers for individual
developers and indie builders, and for every entry it records:

- the official source page the claim was checked against,
- the date it was last verified,
- whether a payment card is required,
- expiry dates and other caveats, in plain language,
- a verification status: verified, partial, unverified, pending terms, or
  retired (dead offers stay listed, marked retired, so people stop chasing
  them).

Status: 9 offers tracked (5 verified, 1 partial, 1 unverified, 1 pending
terms, 1 retired — GitHub Models, caught dead on re-verification 2026-12-10
after its 2026-07-30 retirement). Built for Merry Shipmas (Open build track)
as a single static page with no backend and no tracking.

## Features

- Search by what you need (chat, API, GPU, coding help)
- "No card only" filter
- Filter by verification status, including retired offers
- Expiry countdowns that refresh automatically
- Every entry links to its official source

## How it works

The site is a single static page. Offer data lives in `data.json`; the page
in `index.html` is built from `index.template.html` with the data embedded,
so it opens standalone with no server and no build tooling beyond Python:

```bash
python3 -c "import json; d=json.load(open('data.json')); open('index.html','w').write(open('index.template.html').read().replace('__DATA__', json.dumps(d['offers'], ensure_ascii=False)))"
```

## Contributing

Corrections and new offers are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
The one hard rule: every claim needs an official source link. No source, no
listing.

## License

[MIT](LICENSE)
