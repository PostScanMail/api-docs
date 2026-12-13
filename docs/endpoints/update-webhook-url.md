# Update a Webhook URL

Changes the HTTPS target URL for an existing webhook.

## Request

```http
PUT /api/account-docs/v2/webhooks/{client_id}
```

Replace `{client_id}` with the webhook client ID returned when the webhook was registered.

### Headers

| Header | Required | Description |
| --- | --- | --- |
| `x-api-key` | Yes | Developer API key that owns the webhook |
| `Content-Type` | Yes | `application/json` |

### Body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `target_url` | string | Yes | New publicly reachable HTTPS notification URL |

```json
{
  "target_url": "https://new-domain.example/webhooks/postscanmail"
}
```

## Behavior

Updating the target URL enables all supported webhook events again. If you had disabled any events, configure their settings again after changing the URL.

## Example

```bash
curl -sS -X PUT "https://api.postscanmail.com/api/account-docs/v2/webhooks/WEBHOOK_CLIENT_ID" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target_url":"https://new-domain.example/webhooks/postscanmail"}'
```
