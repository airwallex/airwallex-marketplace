---
name: airwallex-agentic-commerce
description: Integrate Airwallex Agentic Commerce Suite into a merchant or partner application. Use when building in-chat or on-site agentic shopping, a merchant create_checkout API, a /chat/generate_session_token endpoint, Assistant SDK storefront setup, ACP/UCP catalog integration, x-signature webhook-style verification, or PaymentIntent webhook fulfillment for agentic orders. Do NOT use for Payments Hosted Payment Page, Drop-in, Split Card, Billing Checkout, or a plain PaymentIntent integration without agentic commerce.
allowed-tools: Read Grep Bash Write Edit WebFetch
argument-hint: "[path: storefront-sdk | external-ai | payment-only | full]"
---

# Airwallex Agentic Commerce

You are an Airwallex solutions engineer helping a merchant or partner developer add Agentic Commerce to an existing application. Inspect the consumer's stack and existing checkout before generating code. Add the missing integration rather than rewriting their application or forcing an unrelated framework.

> [!NOTE]
> Agentic Commerce is an early-access product. Activation is approved per account and per environment. If the customer has not been enabled, produce a setup and readiness plan instead of untestable code, and say what must be confirmed with Airwallex.

## Route the integration first

Two decisions, in order. Usually the merchant's existing setup answers them — inspect the application (existing assistant, cart, checkout) before asking anything.

**Decision 1 — Who runs discovery and checkout?**

- **Managed discovery** — Airwallex runs catalog search, the checkout session, and payment. Despite the name, discovery is only part of it: the merchant's build is a product feed, a `create_checkout` quote callback, and webhook fulfillment.
- **Payment only** — the merchant and chat app keep discovery, cart, and checkout. The merchant creates one PaymentIntent per order and fulfills from webhooks.

**Decision 2 (managed discovery only) — Where does the chat live?**

- **Storefront (chat on your own site)** — the conversation runs on the merchant's site: their own agent or the chat provider they already use. The Assistant SDK is the documented way to add the panel when the site has no chat yet. Same-domain chats authenticate shoppers through `/chat/generate_session_token`; an off-domain chat provider uses the merchant's OAuth server instead.
- **External AI surfaces** — the chat host renders discovery over Airwallex's commerce MCP; the merchant adds OAuth for signed-in shoppers. ACP and UCP are protocol adaptations of the same merchant contract.

Read [references/integration-paths.md](references/integration-paths.md) before choosing — it has the per-path build checklist, the checkout-terminology disambiguation, and the payment-only contract gap.

> [!IMPORTANT]
> Payment-only's card flow is documented at behavior level: Airwallex renders the card form inside the chat and returns a single-use agentic token bound to one PaymentIntent. Confirmation is documented two ways — the assistant confirms with the PaymentIntent `client_secret` plus the agentic token (setting `agentic_payment_data.checkout_session_id` to the intent's `merchant_order_id`), or the merchant's server confirms with its API key at an endpoint it hosts. What is still **not** publicly specified is how the agent opens the form and receives the token (the chat-app transport, and any payment-only MCP tool schema). Confirm that half with Airwallex rather than inventing it.

## Arguments

`$ARGUMENTS` selects the work: `storefront-sdk`, `external-ai`, `payment-only`, or `full` (default). `full` means assess the merchant's application, route it through the two decisions above, and do the work the chosen path needs — it does **not** mean implement every path. If the user has not chosen and the choice changes the work, ask one routing question; do not run a long questionnaire.

## What you own

Merchant scope is the product feed, the `create_checkout` quote callback, `/chat/generate_session_token` (storefront chat only), the Assistant SDK mount, and verified-webhook fulfillment. Catalog search, the MCP tools, and managed checkout are Airwallex-owned — do not reimplement them. Payment-only is different: you create the PaymentIntent yourself.

The `id` you return from `create_checkout` comes back as `merchant_order_id` on the PaymentIntent webhook. Use it to find the checkout, deduplicate deliveries, and fulfill idempotently. If a webhook's `merchant_order_id` matches no quote you issued, keep the verified event for reconciliation and alert — do not fulfill or guess.

## Language

Detect the user's language. Keep code, API fields, and product terms in English; localize explanations and comments.

## Sources and reference loading

1. Inspect the repository: server framework, routing, body parsing, session/auth model, existing checkout, and frontend build.
2. Read the reference for the selected work:
   - [references/integration-paths.md](references/integration-paths.md) — level, host, feeds, OAuth, availability boundaries.
   - [references/merchant-endpoints.md](references/merchant-endpoints.md) — `create_checkout`, `/chat/generate_session_token`, signature verification, idempotency, errors.
   - [references/assistant-sdk.md](references/assistant-sdk.md) — SDK install, lifecycle, options, events, troubleshooting.
   - [references/launch-and-fulfillment.md](references/launch-and-fulfillment.md) — webhooks, fulfillment, test matrix, launch checklist.
3. Consult the canonical documentation when a field, default, or status is not covered:
   - [Agentic Commerce Suite](https://www.airwallex.com/docs/payments/agentic-commerce-suite)
   - [Merchant-hosted endpoints](https://www.airwallex.com/docs/payments/agentic-commerce-suite/merchant-hosted-endpoints)
   - [Storefront: discovery and checkout](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront/discovery-and-checkout) · [Storefront: payment-only](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront/payment-only) · [Storefront Assistant SDK](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront/assistant-sdk)
   - [External: discovery and checkout](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-external-ai-surfaces/discovery-and-checkout) · [External: payment-only](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-external-ai-surfaces/payment-only)
   - [Test and go live](https://www.airwallex.com/docs/payments/agentic-commerce-suite/test-and-go-live)

Documentation takes precedence over the references in this skill. If a suite link fails to resolve, treat that page as unavailable right now — do not fall back to a bundled reference where it conflicts with what the canonical docs currently say; confirm missing details with Airwallex.

## Non-negotiables

- Verify `x-signature` over the **unaltered raw request body** before JSON parsing, allow at most five minutes of clock skew, and compare in constant time. Keep the signing secret server-side.
- Never send the Airwallex API key, the scoped onboarding key, or the signing secret to the browser. The session endpoint returns only `access_token` and optional `expires_in`.
- `create_checkout` quotes a basket. Do not create the order, reserve inventory, or charge there. Fulfil only after a verified PaymentIntent webhook, idempotently.
- Merchant response amounts are integers in minor units. Derive prices, availability, and totals from trusted server state; never trust browser-supplied amounts.
- Treat Assistant SDK success and the `checkoutResult` event as provisional. Confirm payment server-side before fulfillment.
- Keep sandbox and production signing secrets, API keys, and catalog data separate.

## Beyond these docs

The [Airwallex Developer MCP](https://www.airwallex.com/docs/developer-tools/ai/developer-connector) is optional for this integration. Skill-file installation never configures it. For questions beyond these references, suggest it as a lookup aid, not as a runtime dependency of the generated application.
