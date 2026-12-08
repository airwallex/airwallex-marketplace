# Integration paths and prerequisites

Canonical sources: [Agentic Commerce Suite](https://www.airwallex.com/docs/payments/agentic-commerce-suite) · [Storefront](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront) · [External AI surfaces](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-external-ai-surfaces) · [Enable Agentic Commerce](https://www.airwallex.com/docs/payments/agentic-commerce-suite/enable-agentic-commerce)

## Contents

- [Two decisions, in order](#two-decisions-in-order)
- [What you build by path](#what-you-build-by-path)
- [Three things called checkout](#three-things-called-checkout)
- [Managed discovery requirements](#managed-discovery-requirements)
- [External AI surfaces and OAuth](#external-ai-surfaces-and-oauth)
- [Payment-only boundaries](#payment-only-boundaries)
- [Credential map](#credential-map)
- [Availability and early access](#availability-and-early-access)

## Two decisions, in order

Routing is two sequential decisions, not three parallel paths.

**Decision 1 — Who runs discovery and checkout?**

| Responsibility | Managed discovery | Payment only |
| --- | --- | --- |
| Product discovery | Airwallex catalog and MCP tools | Merchant and chat app |
| Checkout, pricing, fulfillment selection | Airwallex session/UI; merchant quotes | Merchant and chat app |
| Card collection and tokenisation | Airwallex payment UI | Airwallex isolated payment form |
| PaymentIntent creation | Airwallex on managed checkout completion | Merchant |
| PaymentIntent confirmation | Airwallex | Chat app, using the delegated token |
| Payment notification | Payment Acceptance webhook | Payment Acceptance webhook |
| Order fulfillment | Merchant | Merchant |

Pick the level before the host or protocol. The level decides who owns checkout; host and protocol are separate choices.

**Decision 2 (managed discovery only) — Where does the chat live?**

| Host | Discovery surface | Merchant authentication |
| --- | --- | --- |
| Storefront (chat on your own site) | Chat embedded on the merchant site — the merchant's own agent or chat provider; Assistant SDK when there is no chat yet | Same-domain chats: `/chat/generate_session_token`. Off-domain chat providers: merchant OAuth |
| External AI surface (ACP) | Chat app renders its own UI over the commerce MCP | Merchant OAuth for signed-in shoppers; host protections for guests |
| External AI surface (UCP) | Same, using the UCP tool set | Same OAuth model; UCP carries additional tooling differences |

The Assistant SDK is the documented way to add a conversational surface when the site has none. If the site already has its own assistant or chat provider, managed discovery is still available — the chat stays, and the merchant adds the feed, the quote callback, and shopper authentication. Payment-only is for merchants who keep discovery, cart, and checkout themselves.

## What you build by path

| Merchant builds | storefront-sdk | external-ai | payment-only |
| --- | :---: | :---: | :---: |
| Product feed (Unified JSONL or GMC TSV) | ✅ | ✅ | — |
| `create_checkout` quote callback | ✅ | ✅ | — |
| `/chat/generate_session_token` | ✅ | — | — |
| Merchant OAuth (register/authorize/token endpoints, JWKS, customer identity mapping) | — | signed-in shoppers only | — |
| PaymentIntent per order | — | — | ✅ |
| Verified-webhook, idempotent fulfillment | ✅ | ✅ | ✅ |
| Chat-app payment surface | Assistant SDK panel | host-owned | Airwallex-hosted card form in the chat; the agent-side form invocation is not publicly specified — confirm with Airwallex |

Routing traps this table prevents:

- Do **not** add `/chat/generate_session_token` to an external-surface integration — it authenticates the Assistant SDK panel only.
- Do **not** require a product feed or `create_checkout` for payment-only.
- Do **not** implement the Airwallex-owned MCP tools in any path — merchants implement the HTTP callback the service calls.
- Do **not** create PaymentIntents on managed flows — Airwallex creates them at managed checkout completion; the merchant fulfills from webhooks.

## Three things called checkout

| Term | Meaning | Owner |
| --- | --- | --- |
| Managed checkout session | Airwallex-hosted checkout UI and session where the shopper pays | Airwallex |
| `create_checkout` | The merchant's HTTP **quote** callback: returns availability, totals in integer minor units, and fulfillment options. Quotes only — never creates an order, reserves stock, or charges | Merchant implements, Airwallex calls |
| Merchant checkout | The merchant's own cart-and-payment flow, in payment-only | Merchant and chat app |

## Managed discovery requirements

| Requirement | What it means |
| --- | --- |
| Product feed | Provide a Unified JSONL feed or a Google Merchant Center TSV feed. Airwallex ingests it for catalog search |
| Signed checkout API | Your `create_checkout` returns availability, totals, and fulfillment options. See [merchant-endpoints.md](merchant-endpoints.md) |
| Host authentication | SDK session endpoint, or merchant OAuth for signed-in external-chat shoppers |
| Webhook and fulfillment | Receive PaymentIntent webhooks, verify them, and fulfill idempotently. See [launch-and-fulfillment.md](launch-and-fulfillment.md) |

Catalogue ingestion is an onboarding prerequisite for managed discovery, not for payment-only. If the catalog is not ingested, discovery tools return nothing and no amount of frontend work will fix it.

### Protocol choice

ACP and UCP are protocol adaptations of the same commerce service. ACP is the ChatGPT-facing protocol in current documentation; UCP adds its own tool and object shapes. The merchant contract — feed, `create_checkout`, authentication — is shared.

Storefront integrations do not choose a protocol: the Assistant SDK abstracts it, connecting to Airwallex's route itself. The protocol choice is visible only to merchants building directly against the external-surface MCP routes.

One protocol difference that reaches the merchant response: ACP permits `DIGITAL` and `LOCAL_DELIVERY` fulfillment types; UCP must not receive them. If you serve both, filter per protocol rather than returning one response for both.

Tool names and payload shapes are owned by Airwallex. Merchants do not implement the MCP tools; they implement the HTTP callback the service calls.

## External AI surfaces and OAuth

External chat hosts call:

```text
https://mcp.airwallex.com/agentic_commerce/{merchant_open_id}/acp
https://mcp.airwallex.com/agentic_commerce/{merchant_open_id}/ucp
```

The merchant prefix is the public `merchant_open_id` issued at onboarding, never an internal merchant id. Agent-facing endpoints are provisioned per surface and confirmed with Airwallex; never put credentials in those URLs.

For signed-in shoppers, the merchant runs an OAuth 2.0 authorization server. Airwallex requires:

- Register, authorize, and token-exchange endpoints operated by the merchant.
- A JWKS endpoint publishing the signing keys used for access tokens.
- Tokens whose customer identity maps to the Airwallex customer (surfacing downstream as `customer.id` on checkout); the exact claim name is not specified in the current docs.
- A JWT audience pointing at the invoked external MCP URL.

Guests on external hosts carry no shopper credential; the host authenticates to Airwallex over mutual TLS. Do not assume a guest can be upgraded to a signed-in shopper mid-session without re-authenticating.

Availability: ChatGPT, Claude, and Gemini surfaces are described as forthcoming in current documentation. Do not present an external-surface launch date as committed. Confirm availability and hostnames with Airwallex.

## Payment-only boundaries

Payment-only means the merchant keeps discovery, cart, and checkout. The merchant:

1. Finalises the order and amount on its own server.
2. Creates a PaymentIntent with that amount and currency.
3. Gives the PaymentIntent `id` and `client_secret` to the chat app through the agreed application flow.
4. Receives Payment Acceptance webhooks and fulfills from its own order record.
5. Runs reconciliation for orders whose webhook never arrives.

What is **not** required: a product feed uploaded to Airwallex, a `create_checkout` callback, Airwallex-managed checkout sessions, or the SDK session-token endpoint. The chat app and merchant still need their own commerce implementation.

> [!WARNING]
> The card-form flow is documented at behavior level: Airwallex renders the form inside the chat and returns a single-use agentic token bound to one PaymentIntent. Confirmation is documented two ways: the assistant confirms with the PaymentIntent `client_secret` plus the agentic token — sent as [`payment_method.card.agentic_token`](https://www.airwallex.com/docs/api/payments/payment_intents/confirm#confirm.request_body.payment_method.card.agentic_token) with `agentic_payment_data.checkout_session_id` set to the PaymentIntent's `merchant_order_id` — or your server confirms with its API key at an endpoint you host. What is **not** published: how the agent opens the form and receives the token (the chat-app transport) and any payment-only MCP tool schema. Do not invent those; confirm with Airwallex.

Keep the PaymentIntent `client_secret` and any delegated token out of model prompts and conversation history. Pass them through the application/payment channel, not as chat content.

## Credential map

| Credential | Held by | Never send to browser |
| --- | --- | --- |
| Airwallex API access token / API key | Merchant server | Yes |
| End-to-end onboarding API key + Client ID | Submitted to Airwallex at onboarding — must be allowed to create a PaymentIntent (the Airwallex MCP server creates intents on the merchant's behalf) | Yes |
| Guest session-token scoped key | Merchant server — needs only Read on Payment Acceptance → Customs Declarations | Yes |
| Signing secret (`apis.secret_key`) | Merchant server | Yes |
| Session `access_token` | Browser, minted per shopper | No — this is the browser credential |
| Customer client secret | Browser, as the session token for a signed-in shopper | No — short-lived and scoped to that customer |
| PaymentIntent `client_secret` (payment only) | Chat app via the merchant handoff | No — but never in chat content or logs |
| `merchant_open_id` | Public identifier | No — safe in an MCP path |

Do not substitute a PaymentIntent `client_secret` for the SDK session token. They are different credentials with different audiences.

## Availability and early access

- Activation is approved per account.
- Accounts can be limited while the product is in development.
- Sandbox and production access, identifier issuance, signature test data, catalog-loading instructions, and applicable hostnames are coordinated with the Airwallex Account Manager.
- Do not promise a production launch before sandbox validation and a real low-value purchase have succeeded.
