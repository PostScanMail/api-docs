# Register a Webhook

Registers an HTTPS notification endpoint for the API key used in the request. Only one webhook is allowed per API key.

## Request

```http
POST /api/account-docs/v2/webhooks
```

### Headers

| Header | Required | Description |
| --- | --- | --- |
| `x-api-key` | Yes | Developer API key |
| `Content-Type` | Yes | `application/json` |

### Body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `target_url` | string | Yes | Publicly reachable HTTPS URL that will receive webhook notifications |

```json
{
  "target_url": "https://your-domain.example/webhooks/postscanmail"
}
```

## Success response

Returns HTTP 200. The response includes the webhook `client_id`, `target_url`, enabled events, creation/update timestamps, and a `secret_key` for signature verification.

```json
{
  "data": {
    "client_id": "WEBHOOK_CLIENT_ID",
    "target_url": "https://your-domain.example/webhooks/postscanmail",
    "secret_key": "WEBHOOK_SECRET",
    "events": [
      {
        "event": "mail_item.received",
        "is_active": true
      }
    ],
    "created_at": "2026-10-21 10:00:00",
    "updated_at": "2026-10-21 10:00:00"
  }
}
```

All supported events are enabled by default. The `secret_key` is returned only during registration; save it securely. You need it to verify the `X-PostScanMail-Signature` header on deliveries.

## Example

```bash
curl -sS -X POST "https://api.postscanmail.com/api/account-docs/v2/webhooks" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target_url":"https://your-domain.example/webhooks/postscanmail"}'
```

See [Webhook notifications](webhook-notifications.md) for event types, payloads, and signature verification.
