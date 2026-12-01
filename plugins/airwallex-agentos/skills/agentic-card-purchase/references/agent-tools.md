# Agentic Issuing MCP tools — usage notes

The MCP tool manifest already self-declares each tool's parameters, types, and
required-ness. This file does **not** restate that — it covers how to use the
tools for this flow and the **non-obvious behaviours and rejections** that aren't
visible from the manifest. Check the live manifest for exact signatures.

The skill drives three gated `agent_*` card tools plus a few generally-available
reads (`retrieve_card_limits`, `list_cardholders`, `list_issuing_transactions`).
The agent passes business intent and inspects what comes back; it never assembles
merchant locks or hand-built controls beyond what's noted below.

## Finding a reusable card — `list_agent_cards` + `retrieve_card_limits`

- `list_agent_cards` enumerates agent-usable cards, but its view does **not**
  include the remaining limit / headroom — that's a separate call. Never infer
  headroom from the list.
- Call `retrieve_card_limits` on a candidate for its real limits and current
  spend, and compute headroom from that. It works on agent cards (an agent card
  is just a regular card with spend controls).
- A reuse candidate is an **active, agent-usable** card whose real headroom
  comfortably covers the purchase. The card currency need **not** match the
  purchase currency — cross-currency authorization is automatic; just make sure
  the headroom absorbs the converted cost.

## Resolving a cardholder — `list_cardholders`

Only needed when creating a card and no cardholder is available from existing
cards. Use one whose status is `READY`. If none is `READY`, **stop** — creating
a cardholder needs real personal/business details this skill must not fabricate
(direct the user to card-provisioning).

## Creating a card — `create_agent_card`

Mints a VIRTUAL, agent-usable card. Non-obvious bits that aren't clear from the
manifest:

- Spend ceilings go in `authorization_controls.transaction_limits.limits` (a
  list of `{ interval, amount }`). A **positive `MONTHLY` limit is required** —
  a create without one is rejected, and other intervals can't substitute. Add a
  `PER_TRANSACTION` entry for the per-purchase ceiling.
- Currency is a single field on that block,
  `authorization_controls.transaction_limits.currency`, which **defaults to
  USD** — for a non-USD purchase set it explicitly, or the card is minted in USD.
- Single-use: set `authorization_controls.allowed_transaction_count` to
  `"SINGLE"` (defaults to `"MULTIPLE"`), and only when the user explicitly asks.
- The tool exposes many other optional fields (extra cardholders, client
  metadata, funding/usage, alerts, merchant-country/brand controls). They're out
  of scope for a standard single-purchase card — don't pass them unless the user
  asks.

Rejections to expect:

- **Unsupported currency** → ask the user for a supported currency; don't guess
  an allow-list.
- **Any other rejection** → surface it plainly and **stop. Do not silently
  switch to a different card** — the user approved *creating* a card, so reusing
  an existing one is a different decision that needs fresh approval (see the
  single-approval-gate rule in `SKILL.md`).

## Tokenizing for checkout — `create_agent_card_token`

Mints a checkout-scoped, single-use credential for one purchase against an
agent-usable, active card. Non-obvious bits:

- `merchant_url` and `merchant_country_code` are **required** (not optional).
- Only works on an **agent-usable** card; tokenizing a regular provisioned card
  is rejected — create an agent card first.
- Treat the response (`tokenizedPan` / `cvv` / `expiry`) as **transient**: it
  goes straight into the browser-fill step and nowhere else — never echoed,
  logged, or written to a file. Re-mint if a retry is needed. See the credential
  non-negotiable in `SKILL.md` for why this can't be fully guaranteed by
  instruction alone.
