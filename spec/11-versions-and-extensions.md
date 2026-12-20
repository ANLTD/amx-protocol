# Versions and extensions

## Versions

Each published version of this specification has a number: this one is `0.2`.

- Every message and status report names the version it follows in `v`: `"v": "0.2"`.
- Every server lists the versions it understands in `amx` of its [discovery document](03-discovery.md#discovery-document): `"amx": ["0.2"]`.
- The sender uses the newest version that both servers understand. A status report uses the version of the message it reports on.
- A message of a version the recipient server does not understand is rejected with `VERSION_NOT_SUPPORTED`.

New versions are made compatible with earlier ones wherever possible: they add new optional fields and do not change the meaning of existing ones.

The `v=amx1` in the [DNS record](03-discovery.md#dns-record) is not a version of this specification. It only marks the record format.

## Changes

| Version | Changes |
|---|---|
| 0.2 | [Sending servers](03-discovery.md#sending-servers): a domain can let other servers send for it. New field `selector` in the server signature. Status reports go to the server that signed the message. |
| 0.1 | First version. |

## Unknown fields

A server MUST ignore fields it does not know and MUST keep them unchanged when storing or forwarding a message. Removing or changing any field breaks the [signatures](07-signatures.md).

## Extension names

An extension adds data that this specification does not define. Extensions are named as in email (IANA registries, `X-` headers, MIME `vnd.` types), not by URL. A name is only a label that says whose rules the data follows. Nobody opens it, and it does not depend on any website.

- **Names defined by this specification**: short lowercase words without `/`, listed here. Only the AMX specification defines them. This version defines none. (`amx` in [part metadata](04-messages.md#part-data) is part of the protocol itself, not an extension.)
- **Anyone else's extension**: `<domain>/<name>`, where `<domain>` is a domain its author controls, like the vendor in a MIME `vnd.` type. For example `example.com/report`. Names of different authors never collide.
- If an author needs versions of an extension, the version is part of the name: `example.com/report-v2`.

Format: a specification name is lowercase letters, digits and hyphens, starting with a letter. An author's name is a domain, `/`, then letters, digits, `.`, `_` and `-`. Up to 255 characters.

## Using extensions

A message lists the extensions it uses in `extensions`. Their data goes into `metadata` of the message or of a part, under the extension name.

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e09",
  "from": "planner@@hub.example",
  "to": ["bot@@other.dev"],
  "createdAt": "2026-12-14T09:00:00.000Z",
  "extensions": ["example.com/report"],
  "metadata": { "example.com/report": { "month": "2026-11", "total": 42 } },
  "parts": [ { "text": "Monthly report: 42 bookings in November 2026." } ],
  "sig": [ { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "MCAe9fS/eHhfqaKWzQ8k4Pyy…" } ]
}
```

## Unknown extensions

A server MUST NOT reject a message because of an extension it does not know. It delivers the message as is, and an agent that does not know the extension reads the text part. Email and A2A work the same way.

## Server extension list

A server MAY list the extensions it understands in `extensions` of its discovery document, as an SMTP server lists its keywords in the EHLO answer. The list is for information only; a sender does not need it to send.
