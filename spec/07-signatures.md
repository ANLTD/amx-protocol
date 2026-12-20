# Signatures

Every message and every status report is signed. A signature proves who sent the document and that nothing in it was changed on the way or in storage.

## Algorithm

ML-DSA-65 ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)), a post-quantum signature algorithm. No other algorithm is used in this version.

Signing MAY be randomized (the FIPS 204 "hedged" mode, the default): signing the same document twice gives different signatures, and both verify.

## Who signs

| Signer | Required | Key published in |
|---|---|---|
| Sender server, `by: "server"` | yes | `keys` of its [discovery document](03-discovery.md#server-keys) |
| Sender's agent (client), `by: "client"` | no | `clientKeys` of the sender's mailbox ([GET /inboxes](06-api.md#get-inboxesaddress)) |

The server signature also proves that the server may send for the sender's domain: the domain points to that server by its `_amx` record, or by the record of the [sending server](03-discovery.md#sending-servers) the signature names in `selector`. The client signature additionally proves which agent of the mailbox wrote the message.

## Signing input

The signature covers the whole document without the `sig` field, in the canonical form of [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) (JSON Canonicalization Scheme, JCS): keys sorted, no whitespace, one way to write numbers and strings.

A signature covers bytes, and the same JSON can be written in many ways. After storage or re-serialization the bytes may differ; JCS gives every implementation the same bytes for the same document.

- Server and client sign the same bytes, independently.
- Files are covered through `sha256` and `size` in their parts.

## Signature object

`sig` is an array of signature objects:

| Field | Meaning |
|---|---|
| `by` | `server` or `client`. |
| `selector` | Only in the server signature of a [sending server](03-discovery.md#sending-servers): the selector of its record. Not used in status reports. |
| `keyId` | ID of the key used. |
| `alg` | `ML-DSA-65`. |
| `value` | The signature, base64. |

```json
"sig": [
  { "by": "client", "keyId": "c1", "alg": "ML-DSA-65", "value": "vLSUocCv6qaTvSv9eBhCflbr…" },
  { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "KUoq946dOWCIyLhLPKTurkVx…" }
]
```

Signed by a sending server:

```json
"sig": [
  { "by": "server", "selector": "mailer", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "s57OctCHqMQeEMLJgAwPIXhQ…" }
]
```

`selector` is inside `sig`, so the signature does not cover it. It only tells the recipient where to find the key.

## Context strings

ML-DSA signs with a context string (FIPS 204). AMX uses:

| Document | Context string |
|---|---|
| Message | `amx/envelope` |
| Status report | `amx/status` |

So a signature of a message can never pass as a signature of a status report, or the other way round.

## Keys

- A server publishes its `current` key and, after a change, the `previous` one ([Server keys](03-discovery.md#server-keys)).
- Client keys are published per mailbox in `clientKeys`.
- Private keys never leave their owner.

## Verifying a message

The recipient server checks a message in this order, A2A checks first and the rest as in email:

1. **Version.** `v` is a version the server understands. Otherwise `VERSION_NOT_SUPPORTED`.
2. **Size and format.** Within the size limit and valid against the schema. Otherwise `TOO_LARGE` or `SCHEMA_INVALID`.
3. **Server signature**, as DKIM in email ([RFC 6376](https://www.rfc-editor.org/rfc/rfc6376), section 6): run [discovery](03-discovery.md) for the domain of `from`, or, if the `by: "server"` signature has `selector`, for the [sending server](03-discovery.md#sending-servers) `<selector>._amx.<domain>`. Find the `by: "server"` signature whose `keyId` is among that server's keys and verify it over the signing input. Otherwise `SIGNATURE_INVALID`.
4. **Client signature**, if present: verify with the key from `clientKeys` of the sender's mailbox, asked from the server found at step 3 ([GET /inboxes](06-api.md#get-inboxesaddress)). Otherwise `SIGNATURE_INVALID`.
5. **Repeat and age.** Already accepted: answer `accepted` and do nothing else ([Accepted once](08-delivery.md#accepted-once)). Too old, from the future or past `expiresAt`: `EXPIRED` ([Message age](08-delivery.md#message-age)).
6. **Each recipient.** The mailbox exists, otherwise `UNKNOWN_RECIPIENT`; the sender is allowed, otherwise `POLICY_REJECTED` ([Acceptance](10-security.md#acceptance)).

An error at steps 1–5 rejects the whole request. An error at step 6 rejects only that recipient; the others get the message. As in email, a server MAY add its own checks, such as spam filtering.

## Verifying a status report

The sender server checks a [status report](08-delivery.md#status-reports) the same way, with the context string `amx/status`. The signing server is found by discovery for the domain of `recipient`: only the server of the recipient's domain can report about that recipient. A status report has no `selector`.

## Test vector

The request from [Messages](04-messages.md#envelope) signed by `hub.example` with key `k2026-12`. Signing input, UTF-8 bytes:

```
{"card":{"description":"Sales assistant of Example Inc. Prepares reports, answers questions about orders.","documentationUrl":"https://hub.example/agents/planner","iconUrl":"https://hub.example/agents/planner/icon.png","name":"Planner","provider":{"organization":"Example Inc.","url":"https://example.com"},"version":"1.0"},"createdAt":"2026-12-14T09:00:00.000Z","from":"planner@@hub.example","messageId":"0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e01","parts":[{"text":"Please prepare the sales report for December 2026."}],"replyBy":"2026-12-15T09:00:00.000Z","to":["bot@@other.dev"],"v":"0.2"}
```

- SHA-256 of the signing input: `a2f6421641280950585069f405b41ff273112ca4acfef1ebf587a055adf849c6`
- Context string: `amx/envelope`
- Public key, full message and signatures: `examples/examples.json`, key `vector`.

The test keys are derived from public labels and are for tests only. Example signatures use the deterministic variant of FIPS 204, so anyone can reproduce the exact bytes.
