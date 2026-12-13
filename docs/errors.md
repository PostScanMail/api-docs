# Errors & Response Codes

The PostScan Mail Developer API returns structured JSON error responses in this format:

```json
{
  "code": 431,
  "message": "Key is revoked, please use the right key and try again."
}
```

> **Access requirement:** You must have an active PostScan Mail account and be registered and authorized to use the Developer API.  
> For onboarding or support, contact [**api@postscanmail.com**](mailto:api@postscanmail.com).

## Common API Errors

| Code | Typical HTTP status | Message / meaning |
| --- | --- | --- |
| `429` | Unauthorized | API key is incorrect. |
| `431` | Unauthorized | API key has been revoked. |
| `430` | Forbidden | Account is closed. |
| `433` | Forbidden | Account does not have access to the requested API. |
| `432` | Method Not Allowed | The HTTP method used for the endpoint is incorrect. |
| `19` | Unprocessable Entity | Invalid inputs were provided. |
| `435` | Unprocessable Entity | A general processing error occurred. Try again later. |
| `434` | Too Many Requests | Too many requests have been sent. |
| `436` | Payment Required | The account has outstanding fees. |
| `18` | Internal Server Error | An internal processing error occurred. |

## Mail Item Action Errors

These errors may be returned by mail item action endpoints such as Open, Discard, Rescan, Shred, and their cancel operations.

| Code | Typical HTTP status | Message / meaning |
| --- | --- | --- |
| `89` | Not Found | Address not found. |
| `9400` | Unauthorized | The specified address is not registered to the account. |
| `9426` | Bad Request | The account store subscription is suspended. |
| `437` | Forbidden | USPS Form 1583 or ID verification is required before the requested action can be performed. |
| `469` | Forbidden | One or more items do not belong to the specified address. |
| `470` | Forbidden | The item cannot be scanned or rescanned because of its current state or type. The exact message may vary by operation. |
| `471` | Forbidden | The current item status does not allow the requested operation. |
| `472` | Forbidden | The item type does not allow the requested operation. |
| `473` | Forbidden | The mail item has already been opened and scanned. |
| `14` | Not Found | Mail item not found. |
| `134` | Forbidden | Deleting the digital copy is not allowed for the requested item or action. |
| `213` | Bad Request | The requested rescan type is not allowed for the item. |

## Webhook Management Errors

Webhook management requests use the same structured error response format and API key authentication as other Developer API endpoints. The Postman collection does not define a separate, complete error-code mapping for webhook-specific validation failures. Check the returned HTTP status, `code`, and `message`; do not assume an undocumented code for a particular webhook condition.

Before registering or updating a webhook, verify that:

- The `target_url` is a publicly reachable HTTPS URL.
- There is not already a webhook registered for the API key. Only one webhook is allowed per API key.
- The `client_id` belongs to the API key when updating the URL, configuring events, or deleting a webhook.
- Event names in the configuration request are supported.

The common errors above may also apply to webhook management, including incorrect or revoked API keys (`429`, `431`), rate limiting (`434`), invalid input (`19`), and internal processing errors (`18` or `435`).

## Webhook Delivery Failures

Webhook delivery is a server-to-server request from PostScan Mail to the registered `target_url`; these delivery results are separate from API error responses returned to API callers.

- Return any 2xx response within 10 seconds to acknowledge a notification. Redirects are not followed.
- Non-2xx responses, timeouts, and connection errors are retried up to three attempts total, after about one minute and then five minutes.
- If all attempts fail, the notification is not recorded as delivered. The completed mail assignment or operation is not reversed.
- Verify the request signature and timestamp before processing the notification. Use `event_id` to prevent duplicate processing.

Your webhook receiver may return an error such as HTTP 401 for a failed signature check or HTTP 400 for an invalid payload. These are receiver responses, not PostScan Mail Developer API error codes.

## Example Error Response

```json
{
  "code": 469,
  "message": "Items don't belong to the specified address."
}
```

## Handling Errors

Integrations should:

1. Check the HTTP status returned by the API.
2. Read the response body's `code` and `message` for the specific API error.
3. Avoid relying only on the numeric API `code`, because some codes may be used with operation-specific messages.
4. Validate `address_id`, `mail_id` or `mail_ids`, and action-specific request parameters before sending an item action request.
5. For rate limiting (`434`), retry with a reasonable backoff strategy instead of immediately repeating the request.
6. Do not retry authorization or validation errors without first correcting the request or account/API access.
7. For webhook deliveries, verify the signature, acknowledge promptly, and process events idempotently using the event ID.

## Support

For API access or integration support, contact [**api@postscanmail.com**](mailto:api@postscanmail.com).
