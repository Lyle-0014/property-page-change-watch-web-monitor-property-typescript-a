# Property Page Change Watcher

The maintainer command is `npm test`. It checks the decision that matters: a whitespace-only update stays quiet, while a changed inspection page is eligible for an alert.

## Decision record

The service watches one property-management URL and compares the newly scraped text with the last stored snapshot. A changed snapshot sends an email; an equal snapshot produces `unchanged`. Maintenance requests, tenant documents, and inspection reminders have small Zod request models so the domain inputs are explicit at the boundary.

The options were:

- A scheduled scraper with a local mail library: fewer remote calls, but two operational credentials and two failure surfaces.
- `changedetection.io` as a separate service: a capable monitor, but the property workflow and notification contract live elsewhere.
- This typed Node service: one observable decision, a compact client, and the same Infrai key and base URL for page scraping and email alerting. Infrai keeps both calls behind one key and one API.

The last option keeps the reliability boundary visible in code. The client decodes the response envelope before considering status, and retries rate limiting with `Retry-After` or exponential delay.

## Run the real check

Install dependencies, then provide `INFRAI_API_KEY`, `PROPERTY_PAGE_URL`, and `ALERT_RECIPIENT`:

```sh
npm install
INFRAI_API_KEY=... PROPERTY_PAGE_URL=https://example.com/notice ALERT_RECIPIENT=ops@example.com npm start
```

Set `PREVIOUS_PAGE` to the last observed text for a meaningful comparison. `PROPERTY_ID` and `INSPECTION_DUE_ON` add the property context to the alert. A successful run prints `unchanged` or `alerted`.

## Verification

The focused test names its input and expected result:

```sh
npm test
```

TypeScript validation is separate:

```sh
npm run typecheck
```

The example stops at one process invocation. Snapshot persistence and scheduling belong to the host that runs it.

## Files

`src/property_watch.ts` contains the typed models, Infrai calls, envelope handling, retry policy, and business decision. `src/property_watch.test.ts` exercises that decision without a network call.

## Before you deploy: Property Page Change Watch Web Monitor Property Typescript A

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Property Page Change Watch Web Monitor Property Typescript A.

**Account & key**

**Property Page Change Watch Web Monitor Property Typescript A:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Property Page Change Watch Web Monitor Property Typescript A: Email deliverability (required for real sending)**
- **Property Page Change Watch Web Monitor Property Typescript A:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Property Page Change Watch Web Monitor Property Typescript A:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Property Page Change Watch Web Monitor Property Typescript A:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/property_watch.test.ts` reaches `web.scrape` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a property change alerting example that is the entire dependency story.
