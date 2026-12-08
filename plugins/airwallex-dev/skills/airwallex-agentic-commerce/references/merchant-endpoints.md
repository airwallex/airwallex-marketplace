# Merchant-hosted endpoints

Canonical sources: [Merchant-hosted endpoints](https://www.airwallex.com/docs/payments/agentic-commerce-suite/merchant-hosted-endpoints) · [Create a checkout](https://www.airwallex.com/docs/payments/agentic-commerce-suite/merchant-hosted-endpoints#create-a-checkout) · [Generate a session token](https://www.airwallex.com/docs/payments/agentic-commerce-suite/merchant-hosted-endpoints#generate-a-session-token)

## Contents

- [Scope](#scope)
- [Endpoint 1: create checkout](#endpoint-1-create-checkout)
- [Request signature](#request-signature)
- [Checkout response](#checkout-response)
- [Lifecycle and idempotency](#lifecycle-and-idempotency)
- [Endpoint 2: generate a session token](#endpoint-2-generate-a-session-token)
- [Errors and operational limits](#errors-and-operational-limits)

## Scope

These are **your** endpoints, hosted on your domain. Airwallex calls `create_checkout`; `/chat/generate_session_token` is called from the shopper's browser by the storefront chat — the Assistant SDK, or your own same-domain chat app.

| Endpoint | Called by | Required for |
| --- | --- | --- |
| `POST /create_checkout` (path is your choice) | Airwallex commerce service | Managed discovery on a storefront or external AI surface |
| `POST /chat/generate_session_token` | The storefront chat (Assistant SDK, or your own same-domain chat app) | Managed discovery where the chat runs on your own domain. An off-domain chat provider uses your OAuth server instead |

Payment-only integrations need neither endpoint. They create a PaymentIntent themselves and keep their existing checkout.

Register the checkout URL as `apis.create_checkout` during onboarding. It must be an absolute HTTPS URL without userinfo. The signing secret (`apis.secret_key`) is issued separately from API access tokens; never reuse or log it.

## Endpoint 1: create checkout

Airwallex calls this when the shopper starts or updates checkout. Your handler must return a quote for the basket Airwallex sends.

### Request

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `line_items` | array | Yes | Items the shopper intends to buy |
| `line_items[].id` | string | Yes | Unique within the request; echo it back unchanged |
| `line_items[].item_id` | string | Yes | Your catalog item or variant id |
| `line_items[].requested_quantity` | integer | Yes | Requested units |
| `currency` | string | Yes | ISO 4217, e.g. `USD` |
| `customer` | object | No | Present when known |
| `customer.id` | string | No | Airwallex Payment Acceptance customer id for a signed-in shopper |
| `customer.email` | string | Yes when `customer` is present | May be empty when unknown |
| `customer.first_name`, `last_name`, `phone_number` | string | No | Treat as personal data; do not log |
| `shipping_address` | object | No | Destination used to price fulfillment |
| `shipping_address.street`, `city`, `postcode`, `country_code` | string | Yes when address is present | `country_code` is ISO 3166-1 alpha-2 |
| `shipping_address.state` | string | No | |

A request with no customer and no address is valid — for example, before the shopper signs in or chooses delivery. Handle it: return pickup or other address-independent options rather than failing.

### Handler rules

1. Verify the signature before parsing or pricing anything.
2. Resolve `item_id` and prices from the merchant's existing server-owned catalog. Preserve its product IDs, prices, and inventory; do not replace supplied catalog data with invented sample products. `line_items[].id` identifies the basket line, not the catalog product. Never accept prices or totals from the request.
3. Check availability and report it; do not reserve stock.
4. Price fulfillment for the supplied address. If no usable address is supplied, return only options that do not need one.
5. Return the same checkout id for repeated requests for the same basket.

## Request signature

Every `create_checkout` call carries:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |
| `x-timestamp` | Epoch milliseconds as a decimal string |
| `x-signature` | Lowercase hex HMAC-SHA256 of `timestamp + rawBody`, with no delimiter |
| `Authorization` | Optional `Bearer …` on the external-chat OAuth path; not the SDK path |

The HMAC key is the signing secret issued at onboarding. The signed string is the timestamp **immediately followed by the unaltered request body**. Any framework that re-serializes JSON after reading it will produce a different signature — capture the raw body.

```ts
import crypto from 'node:crypto';
import express from 'express';

// Capture raw bytes; express.json() alone loses them.
app.post(
  '/create_checkout',
  express.json({
    verify: (req, _res, buf) => {
      (req as express.Request & { rawBody?: Buffer }).rawBody = Buffer.from(buf);
    },
  }),
  (req, res) => {
    const timestamp = req.header('x-timestamp') ?? '';
    const signature = req.header('x-signature') ?? '';
    const rawBody = (req as express.Request & { rawBody?: Buffer }).rawBody;

    // Shape-check both headers before any comparison: a non-numeric timestamp would
    // become NaN in the skew check (NaN comparisons are always false), and a
    // malformed signature must never reach timingSafeEqual, which throws on
    // unequal byte lengths.
    if (!/^\d+$/.test(timestamp) || !/^[0-9a-f]{64}$/.test(signature) || !rawBody) {
      return res.status(401).json({ error: 'missing_signature' });
    }

    const skewMs = Math.abs(Date.now() - Number(timestamp));
    if (skewMs > 5 * 60 * 1000) {
      return res.status(401).json({ error: 'stale_timestamp' });
    }

    const expected = crypto
      .createHmac('sha256', process.env.MERCHANT_SIGNING_SECRET!)
      .update(timestamp)
      .update(rawBody)
      .digest('hex');

    const received = Buffer.from(signature, 'utf8');
    const expectedBuf = Buffer.from(expected, 'utf8');
    if (
      received.length !== expectedBuf.length ||
      !crypto.timingSafeEqual(received, expectedBuf)
    ) {
      return res.status(401).json({ error: 'invalid_signature' });
    }

    const checkout = req.body; // safe to parse only after verification
    return res.json(handleCheckout(checkout));
  },
);
```

Beyond the code above:

- Validate signatures offline against the test vector supplied at onboarding before going live; it catches canonicalisation mistakes before any live call.
- Keep separate signing secrets for sandbox and production.
- Never log the signing secret or full request bodies (they carry customer email, name, phone, and address).

## Checkout response

Return JSON. Only `id` is mandatory.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | string | Yes | Your checkout/order reference. Airwallex sends it back as `merchant_order_id` on the PaymentIntent webhook |
| `line_items` | array | No | Echo each requested item with `id`, `item_id`, `requested_quantity`, and add `available_quantity` |
| `fulfillment` | object | No | `{ "methods": [...] }`; see [launch-and-fulfillment.md](launch-and-fulfillment.md) |
| `totals` | array | No | `{ type, amount, display_text? }` entries in **minor units** |
| `permalink_url` | string | No | Your own checkout page for the same basket |

Availability semantics: `available_quantity` equal to the requested quantity means fully available; lower means partially available; `0` or an omitted item means unavailable. Airwallex surfaces these as out-of-stock or quantity-adjusted messages. Price only the quantity you confirm: when requested quantity exceeds stock, price the sellable quantity and return `available_quantity` as the quantity you can sell for that line (capped at the request).
Totals rules:

- `amount` is an integer in minor units for the currency.
- `type` uses the documented lowercase wire values: `subtotal`, `tax`, `fee`, and `total`. Do not uppercase these enum values. Airwallex adds `fulfillment` after the shopper selects an option; do not include it in the initial quote.
- Detail lines must add up to the `total` line. Every line needs `type`; `display_text` is optional.
- Fulfillment cost is added after the shopper selects an option, so exclude fulfillment from the initial total.
- A zero-cost fulfillment option produces no fulfillment totals entry.
- Do not return negative-priced lines as a substitute for discounts unless your contract defines them.

## Lifecycle and idempotency

- Repeated `create_checkout` calls for the same basket must return the **same** checkout `id`.
- Do not create the order, decrement inventory, or take payment during checkout creation.
- Fulfillment is triggered by the PaymentIntent webhook, not by this endpoint.
- Treat retries as normal: make basket pricing deterministic and safe to repeat.
- Choose ids that are stable for the basket lifetime; do not rotate them per request.

The hosted checkout id is passed through to the PaymentIntent as `merchant_order_id`, which is how you correlate the paid order with your own record.

## Endpoint 2: generate a session token

The Assistant SDK calls `POST {backendUrl}/chat/generate_session_token` from the shopper's browser. The SDK uses the returned token as `Authorization: Bearer …` for MCP tool calls and, by default, chat completions.

### Request

| Part | Value |
| --- | --- |
| Method and path | `POST /chat/generate_session_token` |
| Browser credentials | Sent with cookies (`credentials: 'include'`) |
| `Content-Type` | `application/json` |
| `X-Requested-With` | `awx-shopper-assistant` |
| Body | Empty JSON object |
| `Authorization` | Optional. Your **own** website session token, e.g. `Bearer <merchant_session_jwt>`. Omit for guests |

### Response

```json
{ "access_token": "<token>", "expires_in": 900 }
```

`access_token` is required and must be a non-empty string. `expires_in` is optional; when present it is a lifetime in seconds. Do not add error details that could echo credentials.

### What to mint

| Shopper state | What you do | What `access_token` is |
| --- | --- | --- |
| Guest — no `Authorization` | Call Airwallex `POST /api/v1/authentication/login` with your scoped onboarding API key | The returned Airwallex session Bearer |
| Signed in — validated `Authorization` | Validate the website session with your own auth store, then call `POST /api/v1/authentication/login` and `GET /api/v1/pa/customers/{customer_id}/generate_client_secret` | The customer client secret |

Relevant Airwallex references: [Log in](https://www.airwallex.com/docs/api/authentication/api_access_token/login) · [Generate a customer client secret](https://www.airwallex.com/docs/api/payments/customers/generate_client_secret).

For guest session-token login, use a scoped key with only **Read** access to **Payment Acceptance → Customs Declarations**, not an Admin key. Distinguish this from the end-to-end onboarding API key and Client ID supplied to Airwallex, which must allow PaymentIntent creation. Signed-in customer-secret issuance must use credentials authorized for that operation; do not assume the guest key covers it. Never expose API keys to the browser or return a PaymentIntent `client_secret` here — it is different from the customer client secret.

Operational requirements:

- Allow the browser call cross-origin from your own site; the SDK calls your origin.
- Enforce per-session rate limits on token minting.
- Keep token lifetimes short and let the SDK refresh; do not cache tokens server-side beyond their lifetime.
- Treat an invalid or expired website session as a guest only if your product allows guest shopping; otherwise return an error and let the SDK surface it.
- If you add bot control, the SDK passes a CAPTCHA payload through; validate or forward it according to your provider. The payload shape is not yet fixed, so confirm it before depending on it.

## Errors and operational limits

- Return a 4xx for malformed requests, missing or invalid signatures, stale timestamps, unknown items, or an unusable address. Return 5xx only for genuine server failures.
- Do not return 2xx with an error body for `create_checkout`; the caller expects a quote.
- Keep handler latency low: catalog lookup, availability, and fulfillment pricing should be local or cached.
- Documented error/status schemas, signature-secret encoding details, and retention rules are not fully specified. Confirm them with Airwallex when building strict client behaviour.
