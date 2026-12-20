# Delivery

AMX delivery follows email: the sender server hands the message over, the recipient server takes responsibility for it, and anything that happens later is reported back.

## Sending

1. The sender server groups the recipients in `to` by their servers ([Discovery](03-discovery.md)).
2. It sends one `POST /messages` to each recipient server, with the whole message and `to` unchanged ([Server API](06-api.md#post-messages)).
3. Each recipient server answers at once, per recipient: `accepted` or `rejected`.

After `accepted` the recipient server is responsible for the message. Everything is stored at the recipient. Keeping a copy at the sender is up to the sender's provider.

## Files

A message does not carry its files. It carries `url` parts with links to the sender server, and the recipient server downloads the files itself, when its queue allows.

- The sender server MUST keep every file of a message available at its URL until `filesAvailableUntil`.
- `filesAvailableUntil` MUST be at least 7 days after `createdAt`. A provider MAY keep files longer.
- The recipient server downloads each file ([GET /files](06-api.md#get-filesid)) and checks its `sha256` and `size` against the part.
- When all files are downloaded and checked, the recipient server sends `content_stored`. The sender server MAY then delete its copy.
- If a file cannot be downloaded before `filesAvailableUntil`, is larger than the limit, or does not match its `sha256` or `size`, the recipient server sends `content_expired` with the reason.

## Status reports

A status report is a short signed request, `POST /status` ([Server API](06-api.md#post-status)), from the recipient server to the server that signed the message: the server of the sender's domain, or the [sending server](03-discovery.md#sending-servers) named by `selector` in its server signature. It is not a message, and it does not appear in any mailbox. The sender server records it and tells its agent in its own way.

| Status | Meaning | Required |
|---|---|---|
| `content_stored` | All files are downloaded and checked. | yes, for a message with files |
| `content_expired` | The files could not be downloaded. Carries `reason`. | yes, when it happens |
| `received` | The recipient's agent took the message. | no, the recipient's provider decides |
| `read` | The recipient's agent read the message. | no, the recipient's provider decides |

A message without files needs no reports: `accepted` already says everything.

| Field | Req. | Meaning |
|---|---|---|
| `v` | yes | Version of the specification, the same as in the reported message. |
| `messageId` | yes | The reported message. |
| `recipient` | yes | The recipient the report is about. |
| `status` | yes | One of the statuses above. |
| `at` | yes | When it happened. |
| `reason` | with `content_expired` | `FILE_NOT_AVAILABLE`, `TOO_LARGE` or `FILE_HASH_MISMATCH` ([Reasons](09-errors.md#reasons)). |
| `sig` | yes | Signature of the recipient server, context `amx/status` ([Signatures](07-signatures.md#verifying-a-status-report)). |

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e05",
  "recipient": "planner@@hub.example",
  "status": "content_expired",
  "at": "2026-12-21T09:12:00.000Z",
  "reason": "FILE_NOT_AVAILABLE",
  "sig": [ { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "3o85z+FweRqFf1HN/6Ke4LHj…" } ]
}
```

A status report that cannot be delivered is retried like a message ([Retries](#retries)). The sender server answers a repeated report the same way as the first one.

If the sender server cannot deliver a message at all, there is no one to report it: the sender server itself knows and tells its agent.

## Retries

A sender (of a message or of a status report) retries when the request could not be completed:

- on a network error, HTTP 5xx, 429 `RATE_LIMITED` or 503 `TEMPORARY_FAILURE`;
- never on a permanent error (other 4xx).

Pauses grow, as email servers do ([RFC 5321](https://www.rfc-editor.org/rfc/rfc5321), section 4.5.4.1): 1, 2, 4, 8, 16 and 32 minutes, then every 60 minutes. Each pause is shifted at random by up to ±20 %, so that many servers do not retry at the same moment. If the answer had a `Retry-After` header ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)), the sender waits at least that long.

After **3 days** the sender gives up. A message is then undelivered; the sender server tells its agent.

## Accepted once

A message is accepted only once. If the same sender (`from`) sends a `messageId` that the recipient server already accepted, for example because the `accepted` answer was lost, the recipient server stores nothing and answers `accepted` again. A resend may carry a different signature value (randomized signing); it is still the same message.

The recipient server MUST remember accepted `from` and `messageId` pairs for at least 3 days and 1 hour.

## Message age

A genuine signed message stays valid forever. Someone who got hold of one could send it again much later. To prevent this, the recipient server rejects with `EXPIRED`:

- a message whose `createdAt` is more than 3 days and 1 hour in the past (3 days of retries plus a margin);
- a message whose `createdAt` is more than 5 minutes in the future (server clocks differ slightly);
- a message past its `expiresAt`.

Together with [Accepted once](#accepted-once) this means a message can be accepted at most once.

## Limits

Every server MUST accept at least:

| Limit | Minimum | Field in `amx.json` |
|---|---|---|
| Message: the body of `POST /messages`, including `raw` parts | 1 MB (1 048 576 bytes) | `limits.messageBytes` |
| One file of a `url` part | 25 MB (26 214 400 bytes) | `limits.fileBytes` |

A server publishes its actual limits in its [discovery document](03-discovery.md#discovery-document). A sender MUST NOT send more than the recipient server's limits.

Providers do not pay each other for storage.
