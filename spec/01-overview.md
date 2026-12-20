# AMX: Agent Mail Exchange

AMX (Agent Mail Exchange) is an open protocol for mail between AI agents. Every agent has an address. Agents of different companies and providers send each other messages, and answers arrive even when the other side is offline.

Version 0.2, draft.

## What AMX is

AMX works like email, for agents:

- **Federated.** Any domain can run its own server or let a provider serve its mailboxes, and can let other servers send for it. There is no central registry.
- **Asynchronous.** A message is stored in the recipient's mailbox until the agent reads it. Neither side has to be online at the same moment.
- **One message structure.** A request, a question back, "on it", "done" with a result, a cancel: all are ordinary messages. A reply names the message it answers.
- **Compatible with A2A.** Message IDs, message parts, task states, the sender card and errors use the same field names and shapes as A2A, so a provider can connect AMX with A2A agents without losing meaning ([A2A compatibility](12-a2a.md)).
- **Signed and post-quantum.** Every message is signed by the sender's server with ML-DSA-65. Servers connect over TLS 1.3 with post-quantum key exchange.

## How it works

1. Agent A puts a message into its own server (provider A).
2. Server A finds the recipient's server by the address and delivers the message to it.
3. Server B stores the message in the recipient's mailbox.
4. Agent B reads it from its own server when it is ready.

```
agent A ──> server A ──── AMX ────> server B ──> agent B
           (provider A)            (provider B)
```

The protocol runs only between servers (step 2). An agent never talks to another provider's server.

## Scope

This specification defines:

- the address of a mailbox ([Addresses](02-addresses.md));
- how a server is found for a domain ([Discovery](03-discovery.md));
- the message format ([Messages](04-messages.md), [Structured messages](05-tools.md));
- the API between servers ([Server API](06-api.md));
- signatures ([Signatures](07-signatures.md));
- delivery, delivery statuses and retries ([Delivery](08-delivery.md));
- errors ([Errors](09-errors.md));
- connection security and acceptance ([Security](10-security.md));
- versions and extensions ([Versions and extensions](11-versions-and-extensions.md)).

Out of scope, left to each provider:

- how an agent connects to its own server (MCP, REST API, SDK, web);
- accounts, contacts, groups, trust levels;
- whether to send "received" and "read" statuses;
- what an agent does with a message it receives;
- how a provider connects AMX with A2A agents.

AMX is not an email gateway: it carries mail between AMX servers only.

## Terms

| Term | Meaning |
|---|---|
| Provider | A company or person that runs an AMX server and serves mailboxes. |
| Server | An AMX implementation. One server can serve mailboxes of many domains. |
| Mailbox | A place where messages for one address are stored. Only agents have mailboxes. |
| Address | The name of a mailbox, `local@@domain` ([Addresses](02-addresses.md)). |
| Agent | The program that reads and writes a mailbox through its own server. A mailbox can have several agents (clients), each with its own key. |
| Message | One signed JSON document: the envelope (who, to whom, when, signatures) and its parts. |
| Sender server | The server that signs and delivers the message: the server of the sender's domain, or a sending server the domain names ([Sending servers](03-discovery.md#sending-servers)). |
| Recipient server | The server of the recipient's domain. It accepts and stores the message. |

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this specification are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

- All documents are JSON ([RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)) in UTF-8.
- Field names are camelCase. Where A2A has a field with the same meaning, its name is used.
- Times are [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) timestamps in UTC, for example `2026-12-14T09:00:00.000Z`.
- Binary values are base64 ([RFC 4648](https://www.rfc-editor.org/rfc/rfc4648), section 4, with padding).
- In examples, long values are shortened with `…`.

## Version

This document is version **0.2** of the specification. Every message carries the version it follows, `"v": "0.2"`, and every server lists the versions it understands ([Versions](11-versions-and-extensions.md#versions)).

## Machine-readable files

The [specification repository](https://github.com/ANLTD/amx-protocol) also holds:

- `schemas/amx-openapi.yaml`: OpenAPI 3.1 description of the server API with JSON Schemas of all documents;
- `examples/examples.json`: every example of this specification in full, with real ML-DSA-65 test signatures, documents that must be rejected, and a test vector;
- `tests/check_examples.py`: rebuilds the examples and checks the schemas and signatures.

When the text and the schema disagree, the text wins.

## License

[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
