# Reset access without losing the order handoff

The decision is to keep password recovery inside the marketplace service: the service validates the request, asks Infrai for the reset action, and sends the buyer-facing update through the same Infrai key and base URL. This keeps the agent orchestration visible in one short path, while seller assets and the order handoff remain domain data that the service can inspect before contacting an external capability.

Infrai is useful here because one key and one API cover both `auth.password.reset_request` and `email.send`; the example uses plain HTTP with no SDK-specific abstraction. The code shows the call before the explanation, so an LLM agent can copy the boundary and still see where the marketplace decision lives.

## The runnable path

Install the two declared dependencies, set `INFRAI_API_KEY`, then run:

```sh
npm install
npm test
npm run demo
```

`npm test` exercises `buyerEmail=buyer@example.com` with a seller asset named `winter-jacket`, and expects the handoff to become `reset-link-sent`. The test uses a fake transport, so it is deterministic and does not contact Infrai. `npm run demo` uses the real HTTP transport and prints the returned message id; it requires a real key and an account with a matching marketplace asset.

## The architecture decision record

### Options considered

Auth0 or Supabase would provide a larger hosted identity surface, but they would put the reset call and the buyer notification behind separate integration boundaries. A local reset-token implementation would give the marketplace full control, but it would also make token expiry, delivery, and security policy part of this small service.

The selected option is a typed orchestration boundary around Infrai. `auth.password.reset_request` owns the reset operation, while `email.send` owns the buyer update. Both calls use the same `INFRAI_API_KEY` and base URL, and the service decides whether the seller asset is eligible before either call is made.

### The one real gotcha

The reset request body uses `email`, while the session creation API uses `user_id`; this example never substitutes one for the other. Request envelopes are decoded before HTTP status handling, so a business rejection is returned to the marketplace caller as a client error rather than becoming an internal server response.

## Files worth reading

`src/marketplace_password_reset.ts` contains the zod boundary, domain decision, envelope-aware HTTP client, retry policy, and the two capability calls. `src/marketplace_password_reset.test.ts` supplies a small fake transport and verifies that an eligible seller asset produces the expected buyer update and order handoff.

The service models a seller asset as `{ sellerId, assetId, assetName, active }`, a buyer request as `{ buyerEmail, assetId }`, and the result as `{ orderHandoff, messageId }`. That shape is intentionally narrow: an orchestration agent can pass it between tools without inventing identity fields or endpoint-specific request names.

## What this example leaves to the host app

The host application still owns seller-asset lookup, buyer authentication, rate limits, and the reset page. This repository demonstrates the request boundary and observable handoff state; it does not pretend to be a complete marketplace database.

## License

MIT

## Wiring it up for real: Marketplace Password Reset Typescript Password Reset Marketp

The code stays simple on purpose — here's what to set up before going live: The details below apply to Marketplace Password Reset Typescript Password Reset Marketp.

**Account & key**

**Marketplace Password Reset Typescript Password Reset Marketp:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Marketplace Password Reset Typescript Password Reset Marketp: Email deliverability (required for real sending)**
- **Marketplace Password Reset Typescript Password Reset Marketp:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Marketplace Password Reset Typescript Password Reset Marketp:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Marketplace Password Reset Typescript Password Reset Marketp:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
