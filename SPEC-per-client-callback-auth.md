# Spec: Per-Client Callback Authentication (`X-Callback-Secret`)

**Status:** Proposed — not yet implemented.
**Author:** drafted 2026-07-05 for later implementation.
**Scope:** small, additive, backward-compatible change to the interactive-callback path.

---

## 1. Problem

The gateway is a **shared, multi-tenant service**: many apps (each with its own
API key in `NOTIFICATION_GATEWAY_KEYS`) POST to `/notify`. When a notification
carries interactive `actions`/`callbackUrl`, a phone tap (or reply) causes the
gateway to **POST back to that app's `callbackUrl`** (`dispatchCallback` in
`src/handlers/webhook.ts`).

Today that callback POST is sent with **no authentication** — only
`Content-Type: application/json`:

```ts
// src/handlers/webhook.ts:82
async function dispatchCallback(url: string, payload: any) {
  await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },   // ← no auth
    body: JSON.stringify(payload),
  });
}
```

The receiving app therefore cannot prove a callback actually came from the
gateway. The first consumer (iteratrade's inbound-operator-actions ingress)
**fails closed**: it rejects any callback lacking a valid `X-Callback-Secret`
header with `401` (see §3). So until the gateway sends that header, inbound
actions do not work for that app.

**We must not solve this with a single global secret.** Because the gateway is
shared, a global callback secret would let tenant A forge callbacks to tenant
B's app. The secret must be **per client (per API key)** so the value the
gateway sends is always the *sender's own* secret — never the target's.

> **What already exists vs. what's missing.** The per-tenant *infrastructure*
> exists — `KeyStore` / `ApiKeyData` in KV, managed via the Admin UI
> (`/admin`) + `/api/admin/keys`. What does **not** exist is a per-key callback
> secret field, its propagation into the saved callback state, or the header on
> `dispatchCallback`. This spec adds exactly those.

---

## 2. Current architecture (for the implementer)

| Concern | Where | Note |
|---|---|---|
| Per-client key registry | `src/services/key-store.ts` (`KeyStore`) | `key:<rawKey>` → `ApiKeyData` in KV |
| Client record shape | `src/types.ts` (`ApiKeyData`) | `appId, description, isActive, usage, defaultChatId`… |
| Caller resolved at `/notify` | `src/index.ts:243-251` | `keyData = await keyStore.verifyAndTrack(token)` — **the calling client is known here** |
| Callback state saved per message | `src/index.ts:334-341` → `StateManager.saveState` | `ActionState { callbackUrl, context, createdAt }`, 24h TTL |
| Callback dispatched on tap/reply | `src/handlers/webhook.ts:37,65` → `dispatchCallback` | reads state, POSTs to `callbackUrl` |
| Admin UI (create/edit keys) | inline `dashboardHtml` in `src/index.ts` | ⚠️ there is also a `src/admin/dashboard.html`; reconcile which is authoritative before editing |

The crucial enabler: at `/notify` time the gateway **already knows which client
is calling** (`keyData`). The callback fires later (different request), so the
client's secret must be **carried forward** into `ActionState`.

---

## 3. Wire contract — FROZEN by the first consumer (match it, don't design it)

The receiving side already shipped. **Do not invent a scheme** — match this
exactly, or callbacks silently 401. Source of truth (iteratrade repo):

- `crates/notify-ingress/src/lib.rs:118-127` — reads header **`x-callback-secret`**
  (HTTP header names are case-insensitive; canonical form `X-Callback-Secret`),
  compares it to the app's configured secret with a **constant-time** compare,
  and returns **`401 UNAUTHORIZED`** on absence or mismatch, *before parsing the
  body*.
- `crates/providers/src/notify/interaction.rs:78` — the app's secret comes from
  its own env var `NOTIFICATION_CALLBACK_SECRET`. **This is the exact string the
  gateway must send** for that client.

It is a **static shared secret** (a fixed opaque string echoed in the header) —
**not** an HMAC of the body, not a signature. The header value is the whole
check.

**The callback body already conforms — no body change is needed.** The ingress
reads `event`, `action`/`text`, `user.id`, and `context` (`lib.rs:140,158,170-184`),
which is exactly what `dispatchCallback` already sends:

```jsonc
// button tap  (webhook.ts:37)      // text reply  (webhook.ts:65)
{ "event": "action",                { "event": "reply",
  "action": "<command>",              "text": "<reply text>",
  "user":   { "id": ... },            "user":   { "id": ... },
  "context": { "cid": ..., "nonce": ... } }   "context": { ... } }
```

`context` (with `cid` + `nonce`) is the caller's opaque blob, passed in on
`/notify` and echoed back verbatim — the gateway neither reads nor changes it.

**⟹ The only gateway change is attaching one request header.**

---

## 4. Design

### 4.1 Data model — add an optional per-key secret

Extend `ApiKeyData` (`src/types.ts`), mirroring the existing optional
`defaultChatId` per-tenant field:

```ts
export interface ApiKeyData {
  // …existing…
  defaultChatId?: string;
  callbackSecret?: string;   // [NEW] opaque shared secret sent as X-Callback-Secret on this client's callbacks
}
```

Optional by construction: a key without `callbackSecret` behaves exactly as
today (§5).

### 4.2 Set / rotate the secret (Admin UI + API)

- `KeyStore.createKey` and `KeyStore.updateKey` (`src/services/key-store.ts`)
  accept and persist `callbackSecret` (same pattern as `defaultChatId`).
- `/api/admin/keys` `POST` (create) and `PUT` (update) (`src/index.ts:271-291`)
  pass `body.callbackSecret` through.
- Admin UI (inline `dashboardHtml` in `src/index.ts`): add a **"Callback Secret
  (optional)"** input to the create form and to the edit flow.

**Bootstrapping requirement — the same string must exist on both sides.** The
consumer already has a chosen value in its `NOTIFICATION_CALLBACK_SECRET`. So
the Admin UI **must accept an explicit value** (operator generates one string
and pastes it into both the key record here *and* the consumer's env). A
"generate" helper button is a nice-to-have, but **auto-generate-only is not
acceptable** — it would strand the consumer with a mismatched secret.

Never display the secret back in list views in plaintext beyond what's needed to
confirm/rotate; treat it like the API key itself (write-mostly). Storing it in
KV alongside `ApiKeyData` is consistent with how API keys are already stored.

### 4.3 Carry the secret into `ActionState`

The callback fires in a *later* request than `/notify`, so snapshot the caller's
secret when saving state. In `src/index.ts` where `ActionState` is built
(`:334-341`), and in `ActionState` (`src/types.ts:53-57`):

```ts
export interface ActionState {
  callbackUrl: string;
  context?: Record<string, unknown>;
  createdAt: number;
  callbackSecret?: string;   // [NEW] snapshot of keyData.callbackSecret at /notify time
}

// index.ts, building the state:
const state: ActionState = {
  callbackUrl: payload.callbackUrl,
  context: payload.context,
  createdAt: Date.now(),
  callbackSecret: keyData?.callbackSecret,   // [NEW]
};
```

`StateManager` serializes `ActionState` as JSON, so the new field persists with
no `StateManager` change.

> **Chosen approach (a): snapshot the secret into `ActionState`.** Simplest and
> matches the self-contained-state pattern. Trade-off: rotating a client's
> secret does not change callbacks already in flight (≤24h TTL) — acceptable.
> *(Alternative (b): store the key id in state and re-read the current secret
> from `KeyStore` at dispatch time — buys immediate rotation/revocation of
> in-flight callbacks at the cost of an extra KV read. Deferred; not needed for
> v1.)*

### 4.4 Send the header on dispatch

`dispatchCallback` (`src/handlers/webhook.ts:82`) takes the secret and sends it
**only when present** (backward-compat, §5). Thread it through the two call
sites (`:37`, `:65`) from the looked-up `state.callbackSecret`:

```ts
async function dispatchCallback(url: string, payload: any, callbackSecret?: string) {
  const headers: Record<string, string> = { 'Content-Type': 'application/json' };
  if (callbackSecret) headers['X-Callback-Secret'] = callbackSecret;   // [NEW]
  try {
    await fetch(url, { method: 'POST', headers, body: JSON.stringify(payload) });
  } catch (e) {
    console.error('Failed to dispatch callback:', e);
  }
}
```

---

## 5. Backward compatibility (hard requirement)

This is a shared service; existing tenants and non-interactive callers **must be
provably untouched**.

- `callbackSecret` is **optional**. A key without one ⇒ `state.callbackSecret`
  is `undefined` ⇒ `dispatchCallback` sends **no** `X-Callback-Secret` header ⇒
  request is **byte-identical to today**.
- Non-interactive `/notify` calls (no `actions`/`callbackUrl`) never reach the
  callback path and are entirely unaffected.
- No change to `/notify` request/response shape, to the Telegram/Pushover send
  path, or to any other tenant's behavior.

A regression test must assert the "no secret ⇒ no header" case explicitly.

---

## 6. Security rationale

- **Tenant isolation.** The header value is always the *sender's* secret, keyed
  to the API key that issued the notification. Tenant A never learns and never
  sends tenant B's secret, so A cannot forge a callback that B's app will
  accept. A single global secret would break this.
- **Fail-closed consumer.** The consumer already rejects missing/mismatched
  secrets with `401` and uses a constant-time compare, so a wrong or absent
  secret is safe (it simply doesn't authenticate). The gateway's job is only to
  send the right value.
- **At rest.** The secret lives in KV next to the API key data — same trust
  boundary as the API keys themselves. It is a bearer secret; protect the Admin
  UI (already behind `ADMIN_SECRET`) accordingly.
- **Defense in depth (consumer-side, informational).** The iteratrade consumer
  layers a Telegram `user.id` allowlist (`403`) and a single-use nonce inside
  `context` on top of the secret. The gateway need not know about these — it
  only forwards `context` verbatim, which it already does.

---

## 7. Testing

- **Unit — dispatch:** with a secret ⇒ `fetch` called with
  `X-Callback-Secret: <secret>`; without ⇒ header absent (byte-identical to
  today). Cover both `event:'action'` and `event:'reply'` call sites.
- **Unit — state:** `ActionState` round-trips `callbackSecret` through
  `StateManager` save/get; `keyData.callbackSecret` is snapshotted at `/notify`.
- **Unit — admin:** create/update persist `callbackSecret`; create/update
  without it leaves keys valid and secret-less.
- **Integration (optional):** a `/notify` with `callbackUrl` + a key that has a
  secret, followed by a simulated Telegram `callback_query`, results in an
  outbound POST bearing the header.

---

## 8. Out of scope / future

- HMAC/body-signature callback auth (stronger than a static shared secret).
- Cloudflare Access service tokens / mTLS on the callback leg.
- Approach (b) immediate-rotation semantics (§4.3).
- Callback auth for **Pushover** replies (current interactive path is Telegram
  only; `dispatchCallback` is Telegram-driven in `webhook.ts`).
- Rotating a client's secret and reflecting it in already-issued (≤24h) states.

---

## 9. Implementation checklist

- [ ] `ApiKeyData.callbackSecret?: string` (`src/types.ts`).
- [ ] `ActionState.callbackSecret?: string` (`src/types.ts`).
- [ ] `KeyStore.createKey` / `updateKey` accept + persist `callbackSecret`
      (`src/services/key-store.ts`).
- [ ] `/api/admin/keys` `POST`/`PUT` pass `callbackSecret` through
      (`src/index.ts`).
- [ ] Admin UI: "Callback Secret (optional)" input on create + edit (inline
      `dashboardHtml` in `src/index.ts`; reconcile with `src/admin/dashboard.html`).
- [ ] Snapshot `keyData?.callbackSecret` into `ActionState` at `/notify`
      (`src/index.ts:334-341`).
- [ ] `dispatchCallback(url, payload, callbackSecret?)` sends
      `X-Callback-Secret` iff present; thread from both call sites
      (`src/handlers/webhook.ts:37,65,82`).
- [ ] Tests per §7 (incl. the "no secret ⇒ no header" regression).
- [ ] README/CLAUDE.md: document the per-key callback secret + that the same
      string must be set in the consuming app's `NOTIFICATION_CALLBACK_SECRET`.

---

## 10. Consumer reference (iteratrade — for cross-checking only)

- Ingress handler / header check: `crates/notify-ingress/src/lib.rs:111-205`
  (secret at `:118-127`, `user.id` allowlist at `:138-147`, `context.cid/nonce`
  at `:149-166`, `event` mapping at `:170-189`).
- Consumer secret env: `NOTIFICATION_CALLBACK_SECRET`
  (`crates/providers/src/notify/interaction.rs:78`).
- The consuming feature is opt-in and off by default; it also needs a public
  tunnel (Cloudflare Tunnel) to reach the ingress. Those are the consumer's
  concern — the gateway only needs to send the header specified here.
