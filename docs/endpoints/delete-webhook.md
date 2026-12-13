# Delete a Webhook

Deletes the webhook and stops all of its event subscriptions. No further notifications are sent to that target URL.

## Request

```http
DELETE /api/account-docs/v2/webhooks/{client_id}
```

Replace `{client_id}` with the webhook client ID returned during registration.

### Headers

| Header | Required | Description |
| --- | --- | --- |
| `x-api-key` | Yes | Developer API key that owns the webhook |

## Success response

Returns HTTP 200:

```json
{
  "data": {
    "client_id": "WEBHOOK_CLIENT_ID",
    "deleted": true
  }
}
```

## Example

```bash
curl -sS -X DELETE "https://api.postscanmail.com/api/account-docs/v2/webhooks/WEBHOOK_CLIENT_ID" \
  -H "x-api-key: YOUR_API_KEY"
```
