# Fraeno website

This repository contains the public website for [fraeno.com](https://fraeno.com),
its browser and content checks, and the contact Worker used by the access form.

Fraeno's proprietary validation engine and hosted control plane are maintained
in separate private repositories. No engine source, runner source, release
automation, or customer validation logic belongs in this repository.

## Local checks

```bash
python3 -m pip install -r requirements-dev.txt
python3 -m pytest tests/test_site.py
npm ci
npx playwright install chromium webkit
npm run test:e2e
node --test contact-worker/test/index.test.mjs
```

The production workflow deploys the exact tested `site/` directory to the
existing Cloudflare Pages project named `fraeno`, then verifies both
`fraeno.com` and `www.fraeno.com` against the deployment commit.

## Public-form protection

Contact and physics-waitlist submissions require server-verified Turnstile tokens for their specific action and production hostname. Keep `TURNSTILE_SECRET_KEY` on `fraeno-contact`; never put it in the site bundle. The managed widget is free. The Worker also bounds streamed bodies and limits each IP to six attempts per minute per Cloudflare location. Contact confirmations have a 24-hour cooldown in the existing KV record; KV is eventually consistent, so this is not a global atomic quota.

Deploy matching `site/` assets first, then run `wrangler deploy --config contact-worker/wrangler.jsonc`. The website workflow publishes the assets; Worker changes still require this separate deployment. Form failures preserve visitor input and reset the challenge for a retry. Email remains available when the challenge cannot load.
