# Fulfillment, testing, and launch

Canonical sources: [Test and go live](https://www.airwallex.com/docs/payments/agentic-commerce-suite/test-and-go-live) · [PaymentIntents API](https://www.airwallex.com/docs/api/payments/payment_intents) · [Merchant-hosted endpoints](https://www.airwallex.com/docs/payments/agentic-commerce-suite/merchant-hosted-endpoints)

## Contents

- [Fulfillment response shape](#fulfillment-response-shape)
- [PaymentIntent webhook](#paymentintent-webhook)
- [Fulfillment mapping](#fulfillment-mapping)
- [Test matrix](#test-matrix)
- [Launch checklist](#launch-checklist)

## Fulfillment response shape

`create_checkout` may return:

```json
{
  "fulfillment": {
    "methods": [
      {
        "id": "std-shipping",
        "type": "SHIPPING",
        "line_item_ids": ["line_item_001"],
        "destinations": [{ "id": "dest-us-west" }],
        "options": [
          {
            "id": "usps-ground",
            "title": "USPS Ground",
            "cost": 500,
            "earliest_delivery_at": "2026-12-01T00:00:00Z",
            "latest_delivery_at": "2026-12-05T00:00:00Z"
          }
        ]
      }
    ]
  }
}
```

Rules:

- `type` is one of `PICKUP`, `SHIPPING`, `DIGITAL`, `LOCAL_DELIVERY`. ACP permits all four; UCP must not receive `DIGITAL` or `LOCAL_DELIVERY`.
- Each method currently covers the whole cart; return every line item id it applies to. At most one method per type.
- `destinations` and `options` are parallel candidate lists: every option is offered for every destination. A combination that is not valid must be its own method.
- Method, destination, and option ids must be globally unique within the response and stable across retries. An id collision makes two different choices indistinguishable to the shopper.
- `option.cost` is an integer in minor units.
- Delivery timestamps are ISO 8601.
- When no address is supplied, return only address-independent methods, such as pickup.

Fulfillment cost is not part of the checkout total. It is added when the shopper selects an option. A zero-cost option produces no fulfillment totals entry.

## PaymentIntent webhook

The merchant must subscribe to Payment Acceptance PaymentIntent events. The webhook is the authoritative signal that payment completed; the SDK `checkoutResult` event, an order-confirmation screen, or a redirect are not.

Signature scheme, from the generic webhooks documentation ([Listen for webhook events](https://www.airwallex.com/docs/developer-tools/webhooks/listen-for-webhook-events)):

- Headers: `x-timestamp` and `x-signature`.
- `x-signature` is the lowercase hex HMAC-SHA256 of the timestamp string immediately followed by the unaltered raw body, with no delimiter.
- Verify over the raw bytes before JSON parsing; reject a timestamp more than five minutes from your clock, in either direction; compare in constant time.
- The credential is the **per-notification-URL secret key** issued for the registered webhook endpoint. Confirm with Airwallex whether that is the same credential as `apis.secret_key`; do not assume it is.

```ts
const timestamp = req.header('x-timestamp') ?? '';
const signature = req.header('x-signature') ?? '';
const rawBody = (req as express.Request & { rawBody?: Buffer }).rawBody; // captured with express.json({ verify })

// Shape-check both headers before any comparison: a non-numeric timestamp would
// become NaN in the skew check (NaN comparisons are always false), and a
// malformed signature must never reach timingSafeEqual, which throws on
// unequal byte lengths.
if (!/^\d+$/.test(timestamp) || !/^[0-9a-f]{64}$/.test(signature) || !rawBody) {
  return res.status(401).end();
}
if (Math.abs(Date.now() - Number(timestamp)) > 5 * 60 * 1000) {
  return res.status(401).end();
}

const expected = crypto
  .createHmac('sha256', process.env.WEBHOOK_SECRET!)
  .update(timestamp)
  .update(rawBody)
  .digest('hex');

if (
  signature.length !== expected.length ||
  !crypto.timingSafeEqual(Buffer.from(signature, 'utf8'), Buffer.from(expected, 'utf8'))
) {
  return res.status(401).end();
}
// Safe to parse only now.
```

The webhook carries the same PaymentIntent object as the API ([sample payload](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront/discovery-and-checkout#sample-payload)):

```json
{
  "name": "payment_intent.succeeded",
  "data": {
    "object": {
      "id": "int_aaaat9w2hgh8mzi1111",
      "merchant_order_id": "mch_co_01EXAMPLE",
      "amount": 16.66,
      "currency": "USD",
      "status": "SUCCEEDED",
      "agentic_payment_data": {
        "fulfillment": [
          {
            "id": "pickup",
            "type": "pickup",
            "line_item_ids": ["line_item_001", "line_item_002"],
            "selected_destination_id": "loc_downtown",
            "selected_option_id": "pu_instore"
          }
        ]
      }
    }
  }
}
```

The event name is carried in `name`, not `type`. Standard PaymentIntent events are documented in [Payment webhooks](https://www.airwallex.com/docs/payments/reference/payments-webhooks).

> [!IMPORTANT]
> **Amount units differ from your quote.** `create_checkout` totals are integer minor units, while the PaymentIntent `amount` is in major units as defined by ISO 4217 ([PaymentIntents API](https://www.airwallex.com/docs/payments/get-started/using-payments-intent-api): "$9.99 is represented as `9.99`"), and the webhook carries that same object. A quote total of `10000` arrives as `100`. Normalize using the currency's documented decimal precision ([supported currencies](https://www.airwallex.com/docs/payments/reference/supported-currencies) lists 0, 2, or 3 — JPY is 0, KWD is 3), never a hardcoded ×100 — a units mismatch rejects every valid payment as underpaid.

Handling rules:

1. Verify the signature as above.
2. Parse only after verification.
3. Treat delivery as at-least-once. Deduplicate on the event id and make fulfillment idempotent keyed by the PaymentIntent or order id.
4. Tolerate out-of-order delivery. A late `processing` event must not undo a completed order.
5. Respond 2xx only after the event is durably recorded. Do slow work asynchronously.
6. Look up the checkout by `merchant_order_id` — the `id` you returned from `create_checkout`. If it matches no quote you issued, keep the verified event for reconciliation and alert; do not fulfill or guess.
7. Keep a reconciliation job for orders whose webhook never arrives or whose processing failed.

Acknowledge unknown event types without error so that new events do not block the endpoint.

## Fulfillment mapping

The webhook carries the shopper's fulfillment selection. Map it back to your own method/option ids:

- Fulfillment types are lowercased in the webhook, compared with the uppercase values in the checkout response.
- The selected method's id is returned as the fulfillment-group identifier.
- Zero-cost options do not appear as a fulfillment totals entry, but the selection is still present in the fulfillment payload.
- If your response offered a destination, the selection identifies it; resolve the address from your own record rather than trusting a webhook-supplied address you did not create.

Do not create the order or reserve stock when quoting checkout. Create it when the verified payment event arrives.

## Test matrix

Coordinate sandbox access with the Account Manager first: enablement, merchant configuration and identifier, signature test data, catalog-loading instructions, and applicable hostnames.

| Area | Cases to run |
| --- | --- |
| Catalogue | Feed ingestion succeeded; search returns variants; unavailable stock is represented |
| Checkout quote | Valid signature accepted; invalid signature rejected; stale timestamp rejected; same basket returns the same id |
| Availability | Fully available; partially available with adjusted totals; unavailable item removed from both `line_items` and any `line_item_ids` |
| Fulfillment | Two or more options; zero-cost option; no address → pickup only; UCP response without `DIGITAL`/`LOCAL_DELIVERY` |
| Identity | Guest checkout; signed-in shopper propagates `customer.id`; external OAuth supplies `customer.id` |
| Session token | Guest token minted; signed-in token minted; invalid website session handled; CORS and cookies correct |
| Webhook | Valid delivery processed; invalid signature rejected; duplicate delivery does not double-fulfill; out-of-order delivery tolerated |
| Assistant SDK | Element mounts; token refresh works; `checkoutResult` does not trigger fulfillment by itself |

Also validate the signature implementation offline against the supplied test vector. This catches canonicalisation mistakes before any live call.

Payment-only integrations skip catalog, checkout quote, fulfillment-response, and OAuth cases; they still test PaymentIntent creation, the handoff, webhook handling, and reconciliation.

## Launch checklist

- [ ] Production signing secret and checkout URL replace sandbox values.
- [ ] Production API keys are stored server-side in a secret manager, not in code or env committed to the repo.
- [ ] Production catalog ingested and search verified.
- [ ] Production webhook endpoint reachable, signature-verified, idempotent, and monitored.
- [ ] Reconciliation job runs and alerts.
- [ ] CSP allows the SDK script, iframe origin, `backendUrl`, and chat endpoint.
- [ ] Signed-in and guest flows both exercised in production configuration.
- [ ] A real low-value purchase completed end to end, including fulfillment.
- [ ] Launch channels and timing agreed with the Account Manager.

Test data: use [test card numbers](https://www.airwallex.com/docs/payments/test-and-go-live/test-card-numbers) for sandbox purchases. Never imply that a sandbox or mocked run charged a real card.
