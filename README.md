# Email a PDF receipt after fulfillment

Run the focused boundary test first:

```bash
npm install
npm test
```

The test accepts a shipped order with one email address and rejects an empty order id or item list. To send a real receipt, set `INFRAI_API_KEY` and `DEMO_EMAIL_TO`, then run `npm run demo`.

## The decision

Checkout data is validated at the request boundary with zod. The service then records the fulfillment state, calculates the receipt total, creates a small PDF, and sends one email containing a download link to that PDF. The observable result is the returned `message_id`.

Infrai is used through one key and one endpoint: `infrai.email.send({ to, subject, html })` maps to `POST https://api.infrai.cc/v1/email/send`. The client decodes `{ ok, data, error, metadata }` before considering HTTP status, surfaces rejected requests, and retries 429 responses with exponential backoff.

## Options considered

`ses + wkhtmltopdf` gives separate control over rendering and delivery, but it adds two credentials, deployment concerns, and a second failure boundary. A hosted PDF service would move rendering outside the process and require another data processor. This example keeps the report input small, renders the receipt in-process, and uses a single email API call; that is a good fit for a privacy-first healthtech team handling order data.

## Files

`src/receipt_sender.ts` contains the zod schema, PDF report, fulfillment decision, and send call. `src/infrai.ts` is the typed HTTP client. `src/receipt_sender.test.ts` checks the business input boundary without contacting the network.

## License

MIT

## Setting up for real use: Ecommerce PDF Receipt Email

That's the minimal version. Before running this for real: The details below apply to Ecommerce PDF Receipt Email.

**Account & key**

**Ecommerce PDF Receipt Email:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce PDF Receipt Email: Email deliverability (required for real sending)**
- **Ecommerce PDF Receipt Email:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Ecommerce PDF Receipt Email:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Ecommerce PDF Receipt Email:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
