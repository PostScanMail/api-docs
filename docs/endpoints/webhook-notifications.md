# Webhook Notifications

These notification examples describe requests sent by PostScan Mail to your registered webhook `target_url`. They are not callable Developer API endpoints; do not send them to PostScan Mail.

Register a webhook and enable the relevant event before expecting notifications. Notifications are sent only after the related assignment or mail operation completes successfully, not while it is pending or in progress.

## Events

| Event | Trigger |
| --- | --- |
| `mail_item.received` | Mail item successfully assigned to one of your mailbox addresses |
| `mail_item.scan_completed` | Open & Scan completes successfully |
| `mail_item.rescan_completed` | Rescan completes successfully |
| `mail_item.discard_completed` | Discard completes successfully |
| `mail_item.shred_completed` | Shred completes successfully |
| `mail_item.consolidation_completed` | Consolidation completes successfully |
| `mail_item.forward_completed` | Forward completes successfully |
| `mail_item.pickup_completed` | Pickup completes successfully |

## Delivery headers

| Header | Description |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-PostScanMail-Event` | Event name |
| `X-PostScanMail-Event-Id` | Unique event ID, also included in the body as `event_id`; use it for deduplication |
| `X-PostScanMail-Timestamp` | Unix timestamp in seconds for the delivery attempt |
| `X-PostScanMail-Signature` | HMAC-SHA256 signature formatted as `sha256=<hex digest>` |

## Payload shape

Common fields:

- `event_name` — Event type
- `event_id` — Unique notification ID
- `created_at` — Date and time the event was generated
- `data` — Event-specific mail item details

Example for a completed scan:

```json
{
  "event_name": "mail_item.scan_completed",
  "event_id": "EVENT_ID",
  "created_at": "2026-10-21 10:00:02",
  "data": {
    "mail_type": "Envelope",
    "mail_id": "MAIL_ID",
    "address_id": 678,
    "operation": "scan",
    "status": "Scan Complete",
    "completed_at": "2026-10-21 10:00:01",
    "cover_image": "https://example.com/api/v2/webhooks/automation/items/1/cover-image?signature=SIGNED_VALUE",
    "pdf_content": "https://example.com/api/v2/webhooks/automation/items/1/pdf-content?signature=SIGNED_VALUE"
  }
}
```

The `data` object can include `mail_type`, `mail_id`, `address_id`, `operation`, `status`, `received_at` or `completed_at`, and signed `cover_image` or `pdf_content` URLs. Fields vary by event. A Forward notification can include multiple mail items as objects in a `data` array.

The `mail_item.received` notification includes assignment status and `received_at`; its `cover_image` is null when no cover image is available. A scanned-content PDF URL may be null when no scanned content is available.

## Signature verification

Verify the signature against the raw request body before parsing JSON:

1. Read the exact raw request body bytes.
2. Create the signed message by concatenating the `X-PostScanMail-Timestamp` value, a period (`.`), and the raw request body.
3. Compute HMAC-SHA256 using the webhook `secret_key`, then encode the digest as lowercase hexadecimal.
4. Prefix the result with `sha256=` and constant-time compare it with `X-PostScanMail-Signature`.
5. Reject the delivery if the timestamp is more than five minutes from the current time.

Do not parse and re-serialize the JSON before signature verification; even equivalent JSON can produce a different byte sequence.

## Acknowledgement and retries

- Respond with any 2xx status within 10 seconds. Redirects are not followed.
- Non-2xx responses, timeouts, and connection errors are retried up to three attempts total, after about one minute and then five minutes.
- If all attempts fail, the event is not recorded as delivered. The completed assignment or mail operation is not affected.

Use `event_id` to make processing idempotent, since a notification can be delivered more than once.

## Related endpoint pages

- [Register a webhook](register-webhook.md)
- [Configure webhook events](configure-webhook-events.md)
- [Update the webhook URL](update-webhook-url.md)
- [Delete a webhook](delete-webhook.md)
