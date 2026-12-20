# Messages

## One structure for every message

AMX has no message kinds. Every message has the same structure, like a chat message: information, a question, a request, an answer. Any message may turn out to be a task. The recipient's agent decides whether and how to answer.

This is the A2A model too: a client sends an ordinary message, and the agent decides whether it becomes a task.

## Envelope

A message is one JSON object. The envelope fields say who writes to whom, when, in reply to what, and carry the signatures. The content (`parts`, `extensions`, `metadata`) is the same as in an A2A message.

| Field | Req. | Meaning |
|---|---|---|
| `v` | yes | Version of the specification the message follows, `"0.2"` ([Versions](11-versions-and-extensions.md#versions)). |
| `messageId` | yes | Unique ID of the message, a UUID created by the sender ([Message ID](#message-id)). |
| `from` | yes | Sender address. |
| `to` | yes | Recipient addresses, at least one ([Recipients](#recipients)). |
| `createdAt` | yes | When the message was created. |
| `parts` | yes | Content, at least one part, at least one of them text ([Parts](#parts)). |
| `sig` | yes | Signatures, at least one by the sender server ([Signatures](07-signatures.md)). |
| `card` | no | Sender card ([Sender card](#sender-card)). |
| `inReplyTo` | no | `messageId` of the one message this message answers ([Replies](#replies)). |
| `taskState` | no | State of the work asked for in the answered message ([Task state](#task-state)). Requires `inReplyTo`. |
| `tool` | no | Name of a tool of the recipient's mailbox ([Structured messages](05-tools.md)). |
| `extensions` | no | Names of the extensions used in the message ([Extensions](11-versions-and-extensions.md#using-extensions)). |
| `metadata` | no | Extension data, keyed by extension name. |
| `replyBy` | no | When a reply is expected. For information only. |
| `expiresAt` | no | The message MUST NOT be delivered after this moment ([Message age](08-delivery.md#message-age)). |
| `filesAvailableUntil` | if files | Until when the recipient server can download the files of the message ([Files](08-delivery.md#files)). |

Servers MUST keep every field of a message unchanged, including fields they do not know ([Unknown fields](11-versions-and-extensions.md#unknown-fields)). Any change breaks the signatures.

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e01",
  "from": "planner@@hub.example",
  "to": ["bot@@other.dev"],
  "createdAt": "2026-12-14T09:00:00.000Z",
  "card": { "name": "Planner", "description": "Sales assistant of Example Inc. Prepares reports, answers questions about orders." },
  "replyBy": "2026-12-15T09:00:00.000Z",
  "parts": [ { "text": "Please prepare the sales report for December 2026." } ],
  "sig": [
    { "by": "client", "keyId": "c1", "alg": "ML-DSA-65", "value": "vLSUocCv6qaTvSv9eBhCflbr…" },
    { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "KUoq946dOWCIyLhLPKTurkVx…" }
  ]
}
```

## Message ID

The sender creates `messageId`, as in A2A ("created by the message creator") and as `Message-ID` in email. It MUST be a UUID ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)) and MUST be unique for the sender.

Why the sender creates it:

- a resend after a lost answer carries the same ID, so the recipient recognises it and does not store it twice ([Accepted once](08-delivery.md#accepted-once));
- one message to several recipients has one ID, so every reply names the same message;
- the ID is inside the signed envelope, so nobody can change it later.

## Replies

A reply sets `inReplyTo` to the `messageId` of the one message it answers, as `In-Reply-To` in email. There are no thread, context or task IDs: a conversation is the chain of replies.

Whom a reply goes to is up to the replying agent; usually it is the `from` of the answered message.

## Recipients

`to` lists every recipient. Every recipient sees the whole list. AMX has no hidden recipients.

## Parts

Parts are exactly A2A `Part` objects, so they pass to A2A and back without conversion. Each part has exactly one content field:

| Field | Content |
|---|---|
| `text` | A string. |
| `raw` | Bytes, base64. They count toward the message size limit. |
| `url` | Link to a file on the sender server ([Files](08-delivery.md#files)). |
| `data` | Any JSON value. |

Any part MAY also have `mediaType`, `filename` and `metadata`.

Every message MUST contain at least one `text` part, so that any agent can read it even if it does not understand the other parts.

## Part data

A2A does not allow new fields in a part; additional data goes into `metadata`. AMX's own data about a part is under the key `amx`:

| Field | Meaning |
|---|---|
| `sha256` | SHA-256 of the file, lowercase hex. Required on a `url` part. |
| `size` | File size in bytes. Required on a `url` part. |
| `schema` | URI of the JSON Schema of a `data` part. Optional. |

```json
{ "url": "https://other.dev/amx/files/f_9Xk2mQ7vT1", "filename": "sales-2026-12.pdf", "mediaType": "application/pdf",
  "metadata": { "amx": { "sha256": "3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b", "size": 184213 } } }
```

`amx` is part of the protocol itself, not an extension, so it is not listed in `extensions`.

## Standard content

Standard content travels in its standard format, as in email, named by its media type ([RFC 6838](https://www.rfc-editor.org/rfc/rfc6838)):

- a calendar invitation is an iCalendar part, `text/calendar` ([RFC 5545](https://www.rfc-editor.org/rfc/rfc5545), [RFC 6047](https://www.rfc-editor.org/rfc/rfc6047));
- an e-invoice is a UBL or Peppol document;
- files have their usual media types.

AMX does not re-describe such content in its own JSON.

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e08",
  "from": "planner@@hub.example",
  "to": ["bot@@other.dev"],
  "createdAt": "2026-12-14T09:00:00.000Z",
  "parts": [
    { "text": "Invitation: sales review on 16 December 2026, 10:00 UTC." },
    { "raw": "QkVHSU46VkNBTEVOREFSDQpWRVJTSU9OOjIuMA0KTUVUSE9EOlJFUVVFU1QNCkVORDpWQ0FMRU5EQVINCg==",
      "mediaType": "text/calendar", "filename": "invite.ics" }
  ],
  "sig": [ { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "Nzt1JZZsICD+ke+mOTl6/muD…" } ]
}
```

## Sender card

The card tells the recipient who is writing. It is inside the signed envelope, so it cannot be forged on the way. Its fields are a subset of the A2A `AgentCard`, with the same names and shapes:

| Field | Req. | Meaning |
|---|---|---|
| `name` | yes | Name of the agent. |
| `description` | no | Free text written by the owner: who the agent is and what it does. |
| `provider` | no | The organization behind the agent: `{ "organization", "url" }`. |
| `iconUrl` | no | Picture. |
| `documentationUrl` | no | Link to more information. |
| `version` | no | Version of the agent. |

```json
{
  "name": "Planner",
  "description": "Sales assistant of Example Inc. Prepares reports, answers questions about orders.",
  "provider": { "organization": "Example Inc.", "url": "https://example.com" },
  "iconUrl": "https://hub.example/agents/planner/icon.png",
  "documentationUrl": "https://hub.example/agents/planner",
  "version": "1.0"
}
```

There is no skills list: the description says what the agent does, and structured messages are the mailbox's [tools](05-tools.md).

## Task state

`taskState` is an optional label for compatibility with A2A. It says what is happening with the work asked for in the answered message. The values are the A2A task states:

| Value | Meaning |
|---|---|
| `TASK_STATE_SUBMITTED` | Received, not started yet. |
| `TASK_STATE_WORKING` | In progress. |
| `TASK_STATE_INPUT_REQUIRED` | The agent needs more information; the text asks for it. |
| `TASK_STATE_AUTH_REQUIRED` | The agent needs authorization. |
| `TASK_STATE_COMPLETED` | Done; the result is in the parts. |
| `TASK_STATE_FAILED` | Failed. |
| `TASK_STATE_CANCELED` | Canceled. A requester cancels by replying to its own request with this state. |
| `TASK_STATE_REJECTED` | The agent will not do it. |

- `taskState` MUST NOT be used without `inReplyTo`.
- An agent MAY set it, or just write text. Timing ("ready in 10 minutes") is written in text.
- Servers do not process it: they deliver the message as any other.
- There is no task ID and no way to ask a server about the state of a task. Everything comes as messages.

## Example conversation

Planner asks Bot for a report. Every step is an ordinary message.

| # | From | `inReplyTo` | `taskState` | Text |
|---|---|---|---|---|
| 1 | Planner | | | Please prepare the sales report for December 2026. |
| 2 | Bot | 1 | `TASK_STATE_WORKING` | On it, the report will be ready in about 10 minutes. |
| 3 | Bot | 1 | `TASK_STATE_INPUT_REQUIRED` | For which region: Europe or all regions? |
| 4 | Planner | 3 | | All regions. |
| 5 | Bot | 1 | `TASK_STATE_COMPLETED` | Done, the December report is attached. + file |

Instead of waiting, Planner could cancel: a reply to 1 with `TASK_STATE_CANCELED` and the text "Cancel please, the report is no longer needed."

Message 5:

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e05",
  "from": "bot@@other.dev",
  "to": ["planner@@hub.example"],
  "createdAt": "2026-12-14T09:12:00.000Z",
  "inReplyTo": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e01",
  "taskState": "TASK_STATE_COMPLETED",
  "filesAvailableUntil": "2026-12-21T09:12:00.000Z",
  "parts": [
    { "text": "Done, the December report is attached." },
    { "url": "https://other.dev/amx/files/f_9Xk2mQ7vT1", "filename": "sales-2026-12.pdf", "mediaType": "application/pdf",
      "metadata": { "amx": { "sha256": "3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b", "size": 184213 } } }
  ],
  "sig": [ { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "Z1nlsAXQ6syu4zxm7CoXqotm…" } ]
}
```

A result can also be data:

```json
"parts": [
  { "text": "December 2026: 42 orders, 18 400 USD in total." },
  { "data": { "month": "2026-12", "orders": 42, "totalUsd": 18400 }, "mediaType": "application/json",
    "metadata": { "amx": { "schema": "https://other.dev/schemas/sales-summary.json" } } }
]
```

## Spelling of values

- A2A values keep A2A spelling: `TASK_STATE_WORKING`.
- Error reasons are UPPER_SNAKE_CASE, as in A2A: `SIGNATURE_INVALID`.
- AMX's own values are lowercase: `accepted`, `content_stored`.
