# Configure Webhook Events

Enables or disables notifications for selected events on an existing webhook. Only the events included in the request change; unlisted events keep their current setting.

## Request

```http
PUT /api/account-docs/v2/webhooks/{client_id}/events
```

Replace `{client_id}` with the webhook client ID returned during registration.

### Headers

| Header | Required | Description |
| --- | --- | --- |
| `x-api-key` | Yes | Developer API key that owns the webhook |
| `Content-Type` | Yes | `application/json` |

### Body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `events` | array | Yes | Event settings to update |
| `events[].event` | string | Yes | Supported webhook event name |
| `events[].is_active` | boolean | Yes | `true` enables notifications; `false` disables them |

```json
{
  "events": [
    {
      "event": "mail_item.received",
      "is_active": true
    },
    {
      "event": "mail_item.scan_completed",
      "is_active": false
    }
  ]
}
```

Supported event names:

- `mail_item.received`
- `mail_item.scan_completed`
- `mail_item.rescan_completed`
- `mail_item.discard_completed`
- `mail_item.shred_completed`
- `mail_item.consolidation_completed`
- `mail_item.forward_completed`
- `mail_item.pickup_completed`

## Success response

Returns the webhook configuration, including its client ID, target URL, event settings, and timestamps.

```json
{
  "data": {
    "client_id": "WEBHOOK_CLIENT_ID",
    "target_url": "https://your-domain.example/webhooks/postscanmail",
    "events": [
      {
        "event": "mail_item.received",
        "is_active": true
      },
      {
        "event": "mail_item.scan_completed",
        "is_active": false
      }
    ],
    "created_at": "2026-10-21 10:00:00",
    "updated_at": "2026-10-21 10:05:00"
  }
}
```

All events are enabled when the webhook is first registered. If the target URL is changed, all events are enabled again.

## Example

```bash
curl -sS -X PUT "https://api.postscanmail.com/api/account-docs/v2/webhooks/WEBHOOK_CLIENT_ID/events" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "events": [
      {"event":"mail_item.received","is_active":true},
      {"event":"mail_item.scan_completed","is_active":false}
    ]
  }'
```
