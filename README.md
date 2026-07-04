# Notification Gateway

A unified notification gateway for **Telegram** and **Pushover**, built with **Cloudflare Workers** and **TypeScript**.

## Features
*   **Universal API**: Single endpoint for multi-channel notifications.
*   **Explicit Routing**: Caller selects the channel per message (`telegram` / `pushover`); defaults to Telegram. `priority` sets Pushover urgency (it does not pick the channel).
*   **Interactive**: Supports Telegram buttons and callbacks.
*   **Secure**: Admin Dashboard, API Key management (KV), and Bearer Token auth.
*   **Developer Friendly**: TypeScript, Vitest, Linting, and Local Development support.

---

## 1. Setup Secrets
You need to generate secrets for your provider authentication.

### Worker Secrets (Set via Wrangler or Dashboard)
| Variable | Description |
| :--- | :--- |
| `ADMIN_SECRET` | Master password for the Dashboard (e.g., `super-secret-pass`) |
| `TELEGRAM_BOT_TOKEN` | From @BotFather (See below) |
| `TELEGRAM_CHAT_ID` | Your Chat ID (See below) |
| `PUSHOVER_API_TOKEN` | Pushover Application Token |
| `PUSHOVER_USER_KEY` | Pushover User Key |

### Telegram Setup
1.  **Create Bot**: Open Telegram, search for **@BotFather**, send `/newbot`. Follow steps. Copy the `HTTP API Token`.
2.  **Get Chat ID**:
    *   Search for **@userinfobot** (or any ID bot).
    *   Click `Start`. It will reply with your `Id`.
    *   *Important*: Send a message "Hello" to your new bot so it can reply to you.

## 2. Infrastructure Setup (One-time)

**1. Login to Cloudflare**
```bash
npx wrangler login
```

**2. Create Database (KV) for Dev and Prod**
```bash
# Production
npx wrangler kv namespace create NOTIFICATION_GATEWAY_KEYS

# Development
npx wrangler kv namespace create NOTIFICATION_GATEWAY_KEYS --env dev
```
*Note: The IDs generated above are already in your `wrangler.toml`. If you re-run this, you must update the IDs in the file.*

**3. Set Secrets**
You need to set secrets for **both** environments (or at least Production).

**For Production:**
```bash
npx wrangler secret put ADMIN_SECRET
npx wrangler secret put TELEGRAM_BOT_TOKEN
npx wrangler secret put TELEGRAM_CHAT_ID
npx wrangler secret put PUSHOVER_USER_KEY
npx wrangler secret put PUSHOVER_API_TOKEN
```

**For Development (Optional):**
```bash
npx wrangler secret put ADMIN_SECRET --env dev
npx wrangler secret put TELEGRAM_BOT_TOKEN --env dev
npx wrangler secret put TELEGRAM_CHAT_ID --env dev
npx wrangler secret put PUSHOVER_USER_KEY --env dev
npx wrangler secret put PUSHOVER_API_TOKEN --env dev
```

## 3. Deployment
The project is configured with **GitHub Actions**.
*   **Dev Deployment**: Open a Pull Request. It will deploy to a `dev` environment.
*   **Prod Deployment**: Merge to `main`. It will deploy to `production`.

Manually:
```bash
npm run deploy
```

## 4. Admin Dashboard (Key Management)
Manage your API keys via the web interface.

1.  Go to `https://notification-gateway.<your-subdomain>.workers.dev/admin`
2.  Enter your `ADMIN_SECRET`.
3.  Create keys for your apps (e.g., "Home Assistant", "Backup Script").
4.  Copy the generated key (it starts with a 32-char UUID).

## 5. How to Use (API)

**Endpoint**: `https://notification-gateway.<your-subdomain>.workers.dev/notify`
**Header**: `Authorization: Bearer <AUTH_KEY>`

### Examples

**Critical Alert (Pushover)**
```bash
curl -X POST https://.../notify \
  -H "Authorization: Bearer my-secret-key" \
  -d '{
    "channel": "pushover",
    "priority": "high",
    "message": "🚨 Garage Door Left Open!"
  }'
```
```bash
curl -X POST https://.../notify \
  -H "Authorization: Bearer my-secret-key" \
  -d '{
  "channel": "telegram",
  "priority": "high",
  "title": "Alert",
  "message": "System Down!",
  "recipient": "123456789", // [Option 1] Single Recipient
  "recipient": ["123", "456"], // [Option 2] Multiple Recipients
  "actions": [...]
}
```

### 3. API Key Management (v4)
Keys can now have a **Default Chat ID**. If no `recipient` is specified in the payload, the gateway will use the key's default. If that is also missing, it falls back to the system default.

**Admin API**:
- `POST /api/admin/keys`: Create key (body: `{ appId, description, defaultChatId }`)
- `PUT /api/admin/keys/:key`: Update key (body: `{ defaultChatId }`)
- `DELETE /api/admin/keys/:key`: Revoke key

**Question/Interactive (Telegram)**
```bash
curl -X POST https://.../notify \
  -H "Authorization: Bearer my-secret-key" \
  -d '{
    "channel": "telegram",
    "message": "Deploy version v1.2?",
    "actions": [
       { "label": "✅ Approve", "command": "approve_v1.2", "type": "button" },
       { "label": "❌ Reject", "command": "reject_v1.2", "type": "button" }
    ]
  }'
```

## 🤖 For AI Agents & Programmatic Consumers

> **Self-contained integration reference for autonomous agents and machine callers.**
> Everything needed to send a notification and correctly interpret the result is in
> this section — you do not need to read any other part of the README.

### Endpoint & auth
- **URL:** `POST https://notification-gateway.<subdomain>.workers.dev/notify`
  (production: `https://notification-gateway.neupsh.workers.dev/notify`)
- **Auth:** `Authorization: Bearer <API_KEY>` — **required**. The key is either the
  `ADMIN_SECRET` or an app key minted in the Admin Dashboard / Admin API. Missing or
  invalid → `401`.
- **Content-Type:** `application/json`.

### Request body
| Field | Type | Required | Default | Semantics |
| :--- | :--- | :--- | :--- | :--- |
| `message` | `string` | ✅ | — | Body text. On **Telegram** it is parsed as **Markdown** (`parse_mode: Markdown`) — escape `_ * [ ] ( )` \`` etc. or the send fails with a Telegram `400`. |
| `title` | `string` | — | none | Telegram: rendered **bold** above the message. Pushover: native title field. |
| `channel` | `"telegram"` \| `"pushover"` \| `"auto"` | — | `telegram` | Explicit channel select — see routing below. |
| `priority` | `"high"` \| `"normal"` \| `"low"` | — | `normal` | **Pushover only.** `high` → Pushover priority `1` (bypasses the recipient's quiet hours). **Telegram ignores `priority`.** |
| `recipient` | `string` \| `string[]` | — | key's `defaultChatId`, else global `TELEGRAM_CHAT_ID` | Telegram chat ID(s). **Pushover ignores `recipient`** and delivers to the worker's configured `PUSHOVER_USER_KEY`. |
| `actions` | `Action[]` | — | none | Interactive buttons — see [two-way](#two-way-receiving-a-reply). |
| `callbackUrl` | `string` | — | none | URL POSTed when a button is tapped (Telegram only). |
| `context` | `object` | — | none | Opaque JSON echoed back with the callback. |

`Action` = `{ "label": string, "type": "button" | "link", "command"?: string, "url"?: string }`.
A `link` action needs `url`; a `button` action needs `command` (Telegram sends it as
`callback_data`; Pushover uses the **first** `link` action as the message's URL).

### Channel routing (differs from the prose in §5 — this is the code-accurate behavior)
Routing is **explicit**, not priority-driven:
- `channel: "telegram"`, `channel: "auto"`, or **omitted** → **Telegram**.
- `channel: "pushover"` → **Pushover**.
- `priority` does **not** select a channel; it only sets Pushover urgency. To reach
  Pushover you **must** set `channel: "pushover"`.
- One request hits one channel. To alert on **both**, send two requests.

### Response — and the one trap that matters
On a well-formed request you always get `HTTP 200` with:
```json
{
  "status": "processed",
  "results": [
    { "recipient": "123456789", "status": "sent", "id": "<provider-msg-id>", "provider": "telegram" }
  ],
  "timestamp": "2026-01-01T00:00:00.000Z"
}
```
⚠️ **`HTTP 200` + `status: "processed"` does NOT mean delivered.** The top-level status
only means the request was accepted and dispatched. A provider failure surfaces
**per-recipient**:
```json
{ "recipient": "123456789", "status": "error", "error": "Telegram API Error: ..." }
```
**Agents MUST inspect every `results[].status`** and treat anything other than `"sent"`
as a delivery failure. Note also: a Pushover `"sent"` means Pushover's API *accepted*
the message — it does **not** guarantee the user's device is registered, licensed, or
un-muted.

### Error responses (non-200)
| Status | Cause | Agent action |
| :--- | :--- | :--- |
| `400` | Missing `message` (or malformed JSON) | Fix payload; do not retry unchanged. |
| `401` | Missing/invalid bearer key | Fix credentials. |
| `403` | Admin-only route without `ADMIN_SECRET` | Not applicable to `/notify`. |
| `404` | Wrong path/method | Use `POST /notify`. |
| `500` | Worker/provider exception | Transient — retry with backoff. |

### Delivery semantics (what the caller owns)
- **Fire-once. No server-side retry, no dedup, not idempotent.** A repeated POST sends a
  repeated message. The **caller** must retry on any non-2xx *and* on
  `results[].status === "error"`, and must dedup if that matters.
- Every response includes an `X-Request-ID` header (echoes your inbound `X-Request-ID` if
  you set one) for log correlation via `npx wrangler tail notification-gateway`.
- No documented rate limit; be polite and back off on `500`s.

### Two-way (receiving a reply)
To get a machine-consumable answer back from a human:
1. Send with `actions` (buttons), a `callbackUrl`, and a `context`.
2. When the user taps a button, the gateway POSTs to your `callbackUrl` with the button's
   `command` and your original `context`, so you can resume the workflow.
```json
{
  "channel": "telegram",
  "message": "Approve deploy v1.2?",
  "callbackUrl": "https://my-agent.example/webhook",
  "context": { "runId": "abc123" },
  "actions": [
    { "label": "✅ Approve", "type": "button", "command": "approve" },
    { "label": "❌ Reject",  "type": "button", "command": "reject" }
  ]
}
```
See [interactive-guide.md](interactive-guide.md) for the callback payload shape.

### Copy-paste examples
```bash
GW="https://notification-gateway.neupsh.workers.dev/notify"; KEY="<your-api-key>"

# Simplest — Telegram, default recipient
curl -sS -X POST "$GW" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"message":"Backup completed."}'

# Loud critical alert — Pushover, high priority (bypasses quiet hours)
curl -sS -X POST "$GW" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"channel":"pushover","priority":"high","title":"DB down","message":"primary unreachable"}'

# Targeted Telegram recipients
curl -sS -X POST "$GW" -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d '{"channel":"telegram","recipient":["111","222"],"message":"deploy finished"}'
```

### Machine-readable request schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NotifyRequest",
  "type": "object",
  "required": ["message"],
  "additionalProperties": false,
  "properties": {
    "message":     { "type": "string" },
    "title":       { "type": "string" },
    "channel":     { "enum": ["telegram", "pushover", "auto"], "default": "telegram" },
    "priority":    { "enum": ["high", "normal", "low"], "default": "normal" },
    "recipient":   { "type": ["string", "array"], "items": { "type": "string" } },
    "callbackUrl": { "type": "string", "format": "uri" },
    "context":     { "type": "object" },
    "actions": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["label", "type"],
        "properties": {
          "label":   { "type": "string" },
          "type":    { "enum": ["button", "link"] },
          "command": { "type": "string" },
          "url":     { "type": "string", "format": "uri" }
        }
      }
    }
  }
}
```

## 6. Local Development & Testing

**Run Locally**:
The project runs locally with `wrangler dev`. It simulates the KV store.
For secrets (Telegram/Pushover keys) to work locally, edit `.dev.vars`:
```bash
# .dev.vars
ADMIN_SECRET=dev-password
TELEGRAM_BOT_TOKEN=...
```

Start the local server:
```bash
npm run dev
# Server running at http://localhost:8787
```

**Testing Quality**:
Run these commands to ensure code quality:
```bash
# Run all checks (Lint, Audit, Test)
pnpm check-all

# Just Tests
pnpm test

# Linting
pnpm lint
```


## 🚀 Interactive Notifications (v3)

You can now add buttons to your Telegram notifications and receive callbacks when users click them.

**Example Request:**
```json
{
  "channel": "telegram",
  "message": "Deploy Production?",
  "callbackUrl": "https://my-app.com/deploy-webhook",
  "context": { "deployId": 123 },
  "actions": [
    { "label": "✅ Yes", "command": "approve" },
    { "label": "❌ No", "command": "reject" }
  ]
}
```

See [Interactive Guide](interactive-guide.md) for full details.

## 🔐 Security
To secure the Webhook Listener:
1.  Set `TELEGRAM_WEBHOOK_SECRET` via `npx wrangler secret put`.
2.  Register your bot webhook with the `secret_token` parameter.

See [Interactive Guide](interactive-guide.md#4-security-recommended).

## 🛠️ Troubleshooting
If you get `500 Internal Server Error`, check the Cloudflare Worker Logs (Real-time logs) in the dashboard to see if a specific API key is failing.
You can tail the logs with:

```
# Pretty format (default)
npx wrangler tail notification-gateway

# JSON format
npx wrangler tail notification-gateway --format json

# Filter by status (ok/error/canceled)
npx wrangler tail notification-gateway --status error

# Filter by search text in console.log messages
npx wrangler tail notification-gateway --search "error"

# Filter by HTTP method
npx wrangler tail notification-gateway --method POST
```
