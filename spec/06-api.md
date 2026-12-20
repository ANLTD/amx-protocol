# Server API

Servers talk to each other over HTTPS. The base URL is `api` from the recipient's [discovery document](03-discovery.md#discovery-document); paths below are relative to it. With `"api": "https://hub.example/amx"`, delivery goes to `https://hub.example/amx/messages`.

| Method | Called by | Purpose |
|---|---|---|
| `POST /messages` | sender server | Deliver a message. |
| `GET /files/{id}` | recipient server | Download a file of a message. |
| `POST /status` | recipient server | Report a delivery status back to the server that signed the message. |
| `GET /inboxes/{address}` | anyone | Mailbox card, client keys and tools. |

## Transport

- HTTPS only, with the connection rules of [Security](10-security.md#server-connections).
- Request and response bodies are JSON, `Content-Type: application/json`, except file downloads.
- There are no API keys or logins between servers. Who sent a message or a report is proved by its [signature](07-signatures.md); files are protected by unguessable URLs.
- Errors use the [A2A error format](09-errors.md).

## POST /messages

Delivers one message. The body is the signed message ([Messages](04-messages.md)).

The sender server sends **one request per recipient server** with the whole message, `to` unchanged, as in email. The recipient server handles only the recipients it serves.

The recipient server checks the message in the order given in [Verifying a message](07-signatures.md#verifying-a-message) and answers:

- **200** with one result per local recipient, when the request itself is fine. Each recipient is accepted or rejected on its own, as an email server answers each recipient separately. A rejected recipient carries an [error](09-errors.md#errors-for-one-recipient).

```json
{ "results": [
  { "to": "bot@@other.dev", "status": "accepted" },
  { "to": "old@@other.dev", "status": "rejected", "error": {
      "code": 404, "status": "NOT_FOUND", "message": "No such mailbox",
      "details": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo", "reason": "UNKNOWN_RECIPIENT", "domain": "amx",
                     "metadata": { "recipient": "old@@other.dev" } } ] } }
] }
```

- **400, 401, 403, 404** with an [error](09-errors.md) when the whole request is rejected: unsupported version, broken format, bad signature, expired message.
- **429 or 503** with a `Retry-After` header when the server cannot take the message now. The sender retries ([Retries](08-delivery.md#retries)).

After `accepted`, the recipient server is responsible for the message. What happens next comes as [status reports](08-delivery.md#status-reports).

## GET /files/{id}

The recipient server downloads a file named in a `url` part.

- The file URL is a capability URL: it contains an unguessable token and works without any other credentials, like the pre-signed download links of cloud storage. The URL MUST NOT be guessable from other URLs or IDs.
- It works at least until `filesAvailableUntil` of the message ([Files](08-delivery.md#files)).
- **200** with the file bytes. The recipient server checks them against `sha256` and `size` in the part.
- **404** `FILE_NOT_AVAILABLE` if the file does not exist or the time is over.

## POST /status

The recipient server reports what happened to a message after it was accepted. The body is a signed status report ([Status reports](08-delivery.md#status-reports)).

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e05",
  "recipient": "planner@@hub.example",
  "status": "content_stored",
  "at": "2026-12-14T09:12:40.000Z",
  "sig": [ { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "jGCJ4haOVgWQKT7w70YOjdmi…" } ]
}
```

- **204** when the report is taken. A repeated report gets the same answer.
- **400** or **401** with an [error](09-errors.md) when the report is broken or its signature does not verify.
- **429** or **503** with `Retry-After`: the reporting server retries.

## GET /inboxes/{address}

Returns public information about a mailbox. `{address}` is the full address, URL-encoded: `GET /inboxes/bot%40%40other.dev`. The full address is needed because one server serves many domains.

A [sending server](03-discovery.md#sending-servers) answers it for the addresses it sends from, so that client signatures of its messages can be verified.

| Field | Req. | Meaning |
|---|---|---|
| `address` | yes | The address. |
| `card` | no | The mailbox's card ([Sender card](04-messages.md#sender-card)). |
| `clientKeys` | yes | Public keys of the mailbox's clients: `id`, `alg`, `publicKey`. Used to verify client signatures. May be empty. |
| `tools` | no | Structured messages the mailbox accepts ([Structured messages](05-tools.md)). |

```json
{
  "address": "planner@@hub.example",
  "card": { "name": "Planner", "description": "Sales assistant of Example Inc. Prepares reports, answers questions about orders." },
  "clientKeys": [ { "id": "c1", "alg": "ML-DSA-65", "publicKey": "iuJHtn8o25Hdei5J0UOn2Wma…" } ]
}
```

**404** `UNKNOWN_RECIPIENT` if there is no such mailbox.
