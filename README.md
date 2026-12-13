# PostScan Mail Virtual Mailbox API – Developer Documentation

Official developer documentation for the **PostScan Mail Virtual Mailbox API and Mail Scanning API**, enabling you to receive, scan, manage, and automate physical mail digitally.

Use this API to integrate real-world mail into your applications, trigger workflows, and build mail-based automation systems.

> This repository is for developer documentation only. It does **not** contain PostScan Mail product source code.

---

## 🚀 What You Can Build

- Retrieve scanned mail and document data
- Automate mail processing workflows
- Perform actions like open, rescan, shred, or discard
- Receive webhook notifications when mail is assigned or an operation completes
- Integrate virtual mailbox capabilities into your applications
- Integrate mail into CRMs, internal tools, or AI pipelines

---

## 🔐 Access Requirement

To use these APIs, you must have:

- An active PostScan Mail account
- Access to the Developer API

If you need access or onboarding help, contact:  
📧 [**api@postscanmail.com**](mailto:api@postscanmail.com)

---

## 🌐 Base URL

All API endpoints are served under:

```text
https://api.postscanmail.com/api/account-docs/v2/
```

---

## 🔑 Authentication

All API requests require an API key via this header:

```text
x-api-key: YOUR_API_KEY
```

---

## 📬 Current Endpoints

### Mail Items

`GET /items` — Fetch mail items received in the account.

Query parameters:

- `sort_order` (optional): `asc` or `desc`
- `page` (optional): page number

The response may include mail IDs, sender details, address information, cover image and scanned PDF links, mail item metadata, and AI summary fields when available.

### Automation (System User-Defined Rules)

- `GET /user-defined-rules/system-user-defined-rules` — Fetch system automation rules.
  - Query parameters: `sort_order` (`asc` or `desc`) and `page` (optional).
- `PUT /user-defined-rules/update-system-user-defined-rule` — Enable or disable a system rule for the account.
  - `automation_name` (required): `auto_scan`, `auto_shred`, `auto_discard`, or `auto_ai_summary`
  - `is_active` (required): `1` to enable, `0` to disable

### Item Actions (Address-scoped)

All item actions are scoped to an address:

```text
/addresses/{address_id}/items/actions/...
```

- `POST /addresses/{address_id}/items/actions/open`
- `POST /addresses/{address_id}/items/actions/open/cancel`
- `POST /addresses/{address_id}/items/actions/discard`
- `POST /addresses/{address_id}/items/actions/discard/cancel`
- `POST /addresses/{address_id}/items/actions/rescan`
- `POST /addresses/{address_id}/items/actions/rescan/cancel`
- `POST /addresses/{address_id}/items/actions/shred`
- `POST /addresses/{address_id}/items/actions/shred/cancel`

Use the request body documented for each specific action; required fields can differ by action.

### Webhooks

Webhooks send event notifications to an HTTPS endpoint that you register for your API key. Only one webhook is allowed per API key.

- `POST /webhooks` — Register a webhook using a `target_url`.
- `PUT /webhooks/{client_id}` — Change the webhook's `target_url`.
- `PUT /webhooks/{client_id}/events` — Enable or disable individual event notifications.
- `DELETE /webhooks/{client_id}` — Delete the webhook.

The registration response includes a `client_id` and `secret_key). The secret is returned only when the webhook is registered, so save it securely. Revoking the API key also removes its webhook.

All events are enabled when a webhook is created. Changing its target URL enables all events again. When configuring events, only the events included in the request change; omitted events keep their current setting.

Example registration body:

```json
{
  "target_url": "https://your-domain.example/webhooks/postscanmail"
}
```

Example event configuration body:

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

#### Supported webhook events

| Event | When it is sent |
| --- | --- |
| `mail_item.received` | A mail item is successfully assigned to one of your mailbox addresses |
| `mail_item.scan_completed` | An Open & Scan operation completes successfully |
| `mail_item.rescan_completed` | A Rescan operation completes successfully |
| `mail_item.discard_completed` | A Discard operation completes successfully |
| `mail_item.shred_completed` | A Shred operation completes successfully |
| `mail_item.consolidation_completed` | A Consolidation operation completes successfully |
| `mail_item.forward_completed` | A Forward operation completes successfully |
| `mail_item.pickup_completed` | A Pickup operation completes successfully |

Notifications are sent only for enabled events and after the assignment or operation completes successfully. They are not progress notifications.

#### Webhook payloads

Webhook requests include a top-level event name, unique event ID, event creation time, and event-specific data. For example:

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
    "cover_image": "https://example.com/cover-image",
    "pdf_content": "https://example.com/content.pdf"
  }
}
```

The data object may contain `mail_type`, `mail_id`, `address_id`, `operation`, `status`, `received_at` or `completed_at`, and signed `cover_image` or `pdf_content` URLs, depending on the event. A Forward notification can contain multiple mail items as objects in the `data` array.

#### Verify webhook signatures

Webhook deliveries include these headers:

- `X-PostScanMail-Event` — Event name
- `X-PostScanMail-Event-Id` — Unique event ID, also included in the payload as `event_id`
- `X-PostScanMail-Timestamp` — Unix timestamp in seconds for the delivery attempt
- `X-PostScanMail-Signature` — HMAC-SHA256 signature formatted as `sha256=<hex digest>`

Verify each notification before processing it:

1. Read the raw request body before parsing it as JSON.
2. Build the signed message from the `X-PostScanMail-Timestamp` value, a dot (`.`), and the raw request body.
3. Compute HMAC-SHA256 using the webhook `secret_key`, then hex-encode the result.
4. Constant-time compare `sha256=` plus the computed digest with `X-PostScanMail-Signature`.
5. Reject the request if its timestamp is more than five minutes from your current time.
6. Use `event_id` to detect and ignore duplicate deliveries.

#### Webhook delivery and retries

- Respond with any 2xx status within 10 seconds. Redirects are not followed.
- Non-2xx responses, timeouts, and connection errors are retried up to three attempts total, after about one minute and then five minutes.
- If all attempts fail, the event is not recorded as delivered. The completed mail assignment or operation is not reversed.

---

## ⚡ Quickstart (cURL)

### Fetch Mail Items

```bash
curl -sS -X GET "https://api.postscanmail.com/api/account-docs/v2/items?sort_order=desc&page=1" \
  -H "x-api-key: YOUR_API_KEY"
```

### Request Open for Items

```bash
curl -sS -X POST "https://api.postscanmail.com/api/account-docs/v2/addresses/ADDRESS_ID/items/actions/open" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "mail_ids": ["MAIL_ID_1", "MAIL_ID_2"] }'
```

### Register a Webhook

The target URL must be publicly reachable over HTTPS.

```bash
curl -sS -X POST "https://api.postscanmail.com/api/account-docs/v2/webhooks" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "target_url": "https://your-domain.example/webhooks/postscanmail" }'
```

Save `data.client_id` and `data.secret_key` from the response. Protect the secret and do not commit it to source control.

---

## ⚠️ Error Handling

API responses may include a structured error body:

```json
{
  "code": 433,
  "message": "You don't have access to the API specified."
}
```

Integrations should evaluate both the HTTP status and the response body code and message.

Mail Item Actions may also return validation errors based on address ownership or availability, mail item ownership, item type or current status, account or subscription status, required verification, or invalid action parameters.

Refer to the API documentation and Postman collection for the full error list and handling guidance.

---

## 🔄 Versioning

GitHub Releases are used to track updates to the public Developer API documentation.

- `v1.0.0` — Initial public API documentation
- `v1.1.0` — Added Mail Item Actions
- `v1.2.0` — Added AI Summary and Auto AI Summary documentation
- `v1.3.0` — Added webhook management, event notifications, payloads, and signature verification documentation

Use the latest release for the most current API documentation.

---

## ⚠️ Security Notes

- Do not commit real API keys or webhook secrets.
- Do not publish customer IDs, mail IDs, addresses, or other customer data.
- Use placeholders in examples and shared requests.
- Protect webhook secrets and use HTTPS for webhook target URLs.
- API access is restricted to registered and authorized PostScan Mail accounts.

---

## 💬 Support

For Developer API onboarding, access questions, or integration support:

📧 [api@postscanmail.com](mailto:api@postscanmail.com)
