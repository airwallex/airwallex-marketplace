# Agentic Issuing MCP tools — usage notes

The MCP tool manifest already self-declares each tool's parameters, types, and
required-ness. This file does **not** restate that — it covers how to use the
tools for this flow and the **non-obvious behaviours and rejections** that aren't
visible from the manifest. Check the live manifest for exact signatures.

The skill drives one gated checkout tool — the card payment-token tool (see
[Tokenizing for checkout](#tokenizing-for-checkout--the-card-payment-token-tool))
— plus generally-available issuing capabilities: listing cards, creating
cards, reading card limits, listing cardholders, and listing issuing
transactions. As
with every skill, discover exact tool names from the session's MCP tool list
(match by manifest description) rather than assuming them — the available set
and names may change between releases (see
[surface-quickstart.md](../../awx-best-practices/references/surface-quickstart.md)).

## Contents

- [Finding a reusable card](#finding-a-reusable-card)
- [Resolving a cardholder](#resolving-a-cardholder)
- [Creating a card](#creating-a-card)
- [Tokenizing for checkout — the card payment-token tool](#tokenizing-for-checkout--the-card-payment-token-tool)

## Finding a reusable card

Only relevant when the user asked to reuse an existing card (or as a fallback
after a failed create) — the default path creates a new card and never lists
the account's cards up front (see `SKILL.md` Step 3).

- List active cards (filter `card_status: "ACTIVE"`). The listing does **not**
  include currency or the remaining limit / headroom — those come from the
  card-limits lookup. Never infer headroom from the list view.
- **Verify the candidate's remaining headroom via the card-limits lookup
  *before* offering it at the gate** — it must comfortably cover the purchase.
  The card currency need **not** match the purchase currency — cross-currency
  authorization is automatic; just make sure the headroom absorbs the
  converted cost.

## Resolving a cardholder

Only needed when creating a card. List cardholders and use one whose status
is `READY`. If none is
`READY`, **stop** — creating a cardholder needs real personal/business details
this skill must not fabricate (direct the user to card-provisioning).

## Creating a card

Creates a standard VIRTUAL, non-personalized COMMERCIAL card. The manifest's
input schema owns the required fields, types, and defaults — this section is
workflow policy only:

- **Size the card to the purchase:** a `MONTHLY` limit plus a
  `PER_TRANSACTION` limit covering the cart, in the purchase currency.
- **`MULTIPLE` use by default; `SINGLE` only when the user explicitly asks**
  for a single-use card.
- **`created_by` is the full legal name of the person requesting the card** —
  ask the user, never fabricate.
- **Omit `program.type`** so the account default is used; on a BIN /
  funding-source mismatch the rejection names the expected type — retry with
  it.
- Merchant/category locks and timed active windows are durable card-policy
  decisions, not purchase sizing: don't add them here, and never claim one
  was applied unless the API response explicitly shows it.

Rejections to expect:

- **Unsupported currency** → ask the user for a supported currency; don't guess
  an allow-list.
- **Program/BIN funding-source mismatch** → the rejection names the expected
  card type; retry the create with that type under the original approval.
- **Any other rejection** → surface it plainly and **stop. Do not silently
  switch to a different card** — the user approved *creating* a card, so reusing
  an existing one is a different decision that needs fresh approval (see the
  single-approval-gate rule in `SKILL.md`).

The same payload constraints apply when creating a card standalone (no
purchase) — see the card-provisioning skill's constraints and
`references/card-templates.md` (those templates target the CLI surface; on
MCP the manifest's input schema governs, with the same core
`authorization_controls` / `program` structure).

## Tokenizing for checkout — the card payment-token tool

Mints a checkout-scoped, single-use payment token for one purchase against an
active card. Find it in the session's tool list by its manifest description
(minting a single-use tokenized card credential for checkout) rather than
assuming a name — it has changed between releases. Non-obvious bits:

- The token tool only works for accounts the connection is authorized for —
  use the user-selected account, never an inferred one.
- Treat the response as a **transient payment token**: it goes straight into
  the browser-fill step and nowhere else — never echoed, logged, or written to
  a file. Re-mint if a retry is needed. See the payment-token non-negotiable in
  `SKILL.md` for the handling requirements.
