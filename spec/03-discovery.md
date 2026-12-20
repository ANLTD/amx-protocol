# Discovery

Before delivering a message, the sender server finds the server of the recipient's domain. This works like MX records in email: a domain points to the server that takes its mail, and that server can be anywhere.

## DNS record

The sender server reads the DNS TXT record `_amx.<domain>`:

```
_amx.example.com.  TXT  "v=amx1; server=hub.example.com"
```

| Tag | Meaning |
|---|---|
| `v=amx1` | Marks the record as an AMX record. It names the format of this DNS record, like `v=spf1` in email, and does not change with versions of the specification. |
| `server` | Host name of the AMX server for this domain. |

Tags are separated by `;`; spaces around them are ignored.

A domain can have several TXT records under `_amx`. As in MTA-STS ([RFC 8461](https://www.rfc-editor.org/rfc/rfc8461), section 3.1), records that do not start with `v=amx1` are ignored. If not exactly one record is left, the domain is treated as having no record.

## No record

If there is no `_amx` record, the server is the domain itself: mail for `bot@@other.dev` goes to `other.dev`.

## Sending servers

A domain can let other servers send messages for it, as in email a domain lets several services send through SPF and DKIM. The server of the `_amx` record receives and sends. A sending server only sends.

Each sending server has its own TXT record, under a name it chooses, the selector:

```
_amx.example.com.         TXT  "v=amx1; server=hub.example.com"
mailer._amx.example.com.  TXT  "v=amx1; server=mailer.example"
news._amx.example.com.    TXT  "v=amx1; server=send.other.example"
```

- The record `<selector>._amx.<domain>` has the same format as the [DNS record](#dns-record) and is read the same way.
- The selector is one DNS label: lowercase letters, digits and inner hyphens, up to 63 characters. The sending server chooses it and gives the domain owner the whole record to add. Adding a sending server changes no other record.
- If `<selector>._amx.<domain>` has no valid record, the selector names no server. Unlike [No record](#no-record), the domain itself is not used.
- A sending server publishes its own [discovery document](#discovery-document) and signs with its own keys. Its server signature names the selector ([Signature object](07-signatures.md#signature-object)).
- A sending server does not receive messages for the domain. Delivery to the domain always goes to the server of the `_amx` record.
- A message signed by a sending server needs version 0.2 or later. If the recipient server lists only earlier versions in `amx`, the sending server cannot deliver the message to it.

## Discovery document

The server describes itself at a well-known URL ([RFC 8615](https://www.rfc-editor.org/rfc/rfc8615)):

```
GET https://<server>/.well-known/amx.json
```

| Field | Req. | Meaning |
|---|---|---|
| `amx` | yes | Versions of the specification the server understands, for example `["0.2"]`. |
| `api` | yes | Base URL of the [server API](06-api.md). The path is the provider's choice. |
| `keys` | yes | Server signing keys, one or two ([Server keys](#server-keys)). |
| `limits` | yes | `messageBytes` and `fileBytes`: the server's actual size limits ([Limits](08-delivery.md#limits)). |
| `extensions` | no | Names of the extensions the server understands, for information only ([Extensions](11-versions-and-extensions.md#extension-names)). |

```json
{
  "amx": ["0.2"],
  "api": "https://hub.example/amx",
  "keys": [
    { "id": "k2026-12", "alg": "ML-DSA-65", "publicKey": "GwHXNY8BL+H2g3eDo6Kf/jUz…", "status": "current" },
    { "id": "k2026-06", "alg": "ML-DSA-65", "publicKey": "JpnLFYBSKuNUgU8wCSIFceVk…", "status": "previous" }
  ],
  "limits": { "messageBytes": 1048576, "fileBytes": 26214400 },
  "extensions": ["example.com/report"]
}
```

Discovery works even when the domain itself has no website: only the DNS record and the server are needed.

The discovery document does not publish who may send to the server's mailboxes ([Acceptance](10-security.md#acceptance)).

## Server keys

Each key has:

| Field | Meaning |
|---|---|
| `id` | Key ID, named in signatures as `keyId`. |
| `alg` | `ML-DSA-65`. |
| `publicKey` | The public key, base64. |
| `status` | `current` or `previous`. |

A server signs with its `current` key. When it changes keys, it keeps the old key listed as `previous`, so messages signed shortly before the change still verify.

## Caching

Servers cache discovery results the way email servers do:

- DNS answers, of `_amx` and of selector records, are kept for their TTL;
- `amx.json` is kept according to its HTTP caching headers ([RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)).

If a signature names a `keyId` that is not in the cached document, the receiving server MUST fetch `amx.json` again once before it rejects the signature. A server that changed keys is then seen at once.
