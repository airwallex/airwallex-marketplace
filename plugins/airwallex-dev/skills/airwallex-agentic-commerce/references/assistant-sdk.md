# Assistant SDK on a storefront

Canonical sources: [Assistant SDK](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront/assistant-sdk) · [Storefront integration](https://www.airwallex.com/docs/payments/agentic-commerce-suite/sell-on-your-storefront) · [Merchant-hosted endpoints](https://www.airwallex.com/docs/payments/agentic-commerce-suite/merchant-hosted-endpoints)

## Contents

- [What the SDK is and is not](#what-the-sdk-is-and-is-not)
- [Install and initialize](#install-and-initialize)
- [Create and mount the assistant](#create-and-mount-the-assistant)
- [Backend token endpoint](#backend-token-endpoint)
- [Chat model hosting](#chat-model-hosting)
- [Appearance and layout](#appearance-and-layout)
- [Lifecycle and events](#lifecycle-and-events)
- [Framework integration](#framework-integration)
- [CSP, isolation, and styling limits](#csp-isolation-and-styling-limits)
- [Troubleshooting](#troubleshooting)

## What the SDK is and is not

The Assistant SDK supplies a conversational shopping surface on the merchant site. It stands in for an external chat app; it does **not** provide the catalog, the checkout quote, or fulfillment. Managed discovery still requires:

- a product feed ingested by Airwallex,
- a signed `create_checkout` endpoint,
- `/chat/generate_session_token` on your backend,
- PaymentIntent webhook handling and fulfillment.

If the merchant keeps their own discovery and checkout, use payment-only instead of this shopping-assistant element. PaymentIntent confirmation is documented; the agent-side form-opening/token-return interface still needs confirmation with Airwallex.

The assistant element is part of `@airwallex/components-sdk`. The documentation currently names a prerelease (`1.36.0-alpha.4`) because the element is not in the stable line; check the documented version before pinning, and do not assume a stable-version import exposes it.

## Install and initialize

```sh
npm install @airwallex/components-sdk@1.36.0-alpha.4
```

```ts
import { init, createElement } from '@airwallex/components-sdk';

await init({
  env: 'demo', // page-level SDK environment; 'prod' for production
  enabledElements: ['aiShoppingAssistant'],
});
```

The `enabledElements` value is the common failure point. Without `'aiShoppingAssistant'`, `createElement('aiShoppingAssistant', …)` cannot return a working element.

The page-level `init({ env })` and the element-level `environment` are separate settings. Keep them aligned: a demo page with a production element (or the reverse) will fail in confusing ways.

## Create and mount the assistant

```ts
import { init, createElement } from '@airwallex/components-sdk';

await init({ env: 'demo', enabledElements: ['aiShoppingAssistant'] });

const assistant = await createElement('aiShoppingAssistant', {
  environment: 'sandbox', // 'production' | 'sandbox' | 'staging'
  backendUrl: 'https://your-store.example.com', // your origin, not the token URL
  appearance: { mode: 'light' },
  uiOptions: {
    title: 'Shopping assistant',
    displayMode: 'panel', // 'panel' | 'popup'
    side: 'right',
  },
});

assistant.mount('#assistant-chat');
```

`backendUrl` is the **origin or base path** of your backend. The SDK appends `/chat/generate_session_token` itself and strips trailing slashes. Do not pass the full endpoint URL.

`merchantId` is optional in the current SDK reference. Use the merchant configuration supplied by Airwallex when setting it; do not treat it as a required option or prohibit it.

## Backend token endpoint

The SDK mints no credentials itself. On first use it calls your endpoint:

- `POST {backendUrl}/chat/generate_session_token`
- `credentials: 'include'` so your website cookies travel
- `X-Requested-With: awx-shopper-assistant`
- an empty JSON body
- your website session in `Authorization` when one is available

It expects `{ "access_token": string, "expires_in"?: number }` and reuses the token for MCP calls and default chat completions. It refreshes shortly before expiry, so keep `expires_in` accurate rather than optimistic.

Contract and token-minting rules: [merchant-endpoints.md → generate a session token](merchant-endpoints.md#endpoint-2-generate-a-session-token).

## Chat model hosting

By default the assistant calls an Airwallex-hosted OpenAI-compatible endpoint for the selected `environment`. To use your own model or provider, supply:

```ts
const assistant = await createElement('aiShoppingAssistant', {
  environment: 'production',
  backendUrl: 'https://your-store.example.com',
  openAICompatibleUrl: 'https://llm.your-domain.example/v1/chat/completions',
  llmToken: process.env.NEXT_PUBLIC_LLM_TOKEN, // browser-visible; prefer a scoped, short-lived token
  model: 'your-model-id',
});
```

- Airwallex-hosted hosting ignores `model`; choosing a model requires merchant hosting.
- The proxy supports chat completions only — not embeddings, file uploads, or model listing.
- If `llmToken` is long-lived, proxy completions through your backend instead of embedding the token in the page.
- Context-limit warnings: set `maxContextTokensForWarning` to the model's context window; the panel warns at 90% of it. It is a warning only and does not trim history.

## Appearance and layout

`appearance.mode` is required whenever `appearance` is supplied (`'light'` or `'dark'`); optional CSS variables cover background, border, text, primary, primary-text, font family, and border radius.

`uiOptions` covers branding and placement. The notable fields: `logoUrl`/`logoAlt`, `title`, `welcomeHeading`, `composerPlaceholder`, `suggestions`, and the layout group — `displayMode` (`'panel'` | `'popup'`), `panelWidth`/`panelHeight`, `zIndex`, `side`, and `offset`.

The panel renders inside a cross-origin iframe. Your site's CSS does not cascade into it; use these options rather than styling selectors.

## Lifecycle and events

```ts
const assistant = await createElement('aiShoppingAssistant', { … });
assistant.mount('#assistant-chat');

const stop = assistant.on('checkoutResult', (result) => {
  // provisional only — confirm the payment server-side
  console.log(result.status, result.referenceId);
});

assistant.open();
assistant.update({ uiOptions: { title: 'Need help?' } });
assistant.refreshSession(); // after your own login/logout

// teardown
stop();
assistant.unmount();
assistant.destroy();
```

Available methods: `mount`, `unmount`, `destroy`, `open`, `close`, `toggle`, `update`, `on`. Events: `ready`, `open`, `close`, `error`, `checkoutResult`, `event`.

`refreshSession` and `maxContextTokensForWarning` appear in earlier SDK builds but not in the current docs' method and property reference — verify them against the installed package version before relying on either.

`checkoutResult.status` is one of `succeeded`, `failed`, or `cancelled`. It is a UI signal, not payment confirmation: fulfill only from the verified PaymentIntent webhook.

If the shopper's login state changes, call `refreshSession()` so the SDK mints a token for the new state. Do not reuse a guest token for a signed-in shopper.

## Framework integration

Create the element after the mount target exists and destroy it when the component unmounts. The integration-specific pitfalls:

- Run `init` once per page; it is not per-component setup.
- Guard against double creation — React Strict Mode mounts effects twice, and two panels will fight over the same mount point.
- If the element is created before the async `init`/`createElement` chain resolves and the component unmounts in between, destroy the element as soon as it resolves rather than leaking it.
- Call `refreshSession()` when the shopper's login state changes so the next token is minted for the new state.

## CSP, isolation, and styling limits

- The panel renders in a cross-origin iframe: your site's CSS does not cascade into it, and you cannot reach into its DOM. Style it through `appearance` and `uiOptions`.
- Cookies for `/chat/generate_session_token` must be same-site with the page, or the request arrives as a guest.
- If your site sets a CSP, allow the SDK script, its iframe origin, `connect-src` for your `backendUrl`, and the chat endpoint you configured.
- The session token stays in the SDK's own context. Do not copy it into application state, logs, or URLs.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `createElement` fails or returns nothing | Missing `'aiShoppingAssistant'` in `enabledElements` | Initialize with the element enabled before creating |
| Token request 401/403 | Website session not sent, or CORS not allowed | Send cookies, allow the merchant origin, check `Authorization` handling |
| Every shopper is treated as a guest | Cookies blocked or cross-site | Make the token endpoint same-site or configure `SameSite`/CORS correctly |
| Chat replies fail, tools work | Custom model URL or token invalid | Check `openAICompatibleUrl`, `model`, and `llmToken`; Airwallex-hosted hosting ignores `model` |
| Products missing | Feed not ingested or checkout not configured | Fix onboarding and catalog ingestion first |
| Checkout never completes | `create_checkout` failing signature or returning unusable totals | Verify with the signing checklist and response rules |
