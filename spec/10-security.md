# Security

## Server connections

Connections between servers are post-quantum from the start, with no fallback.

- TLS 1.3 only.
- Key exchange: `X25519MLKEM768` only. It is a hybrid of the classic X25519 and the post-quantum ML-KEM-768 ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)), and the default first choice of OpenSSL since 3.5 and of major browsers and TLS libraries. The connection stays protected as long as either of the two holds.
- A server MUST refuse a connection that does not use `X25519MLKEM768`.
- Certificates are ordinary web certificates (WebPKI), as for any HTTPS site.

This applies to every request of the [server API](06-api.md): delivery, file downloads and status reports.

## Stored messages

- The provider can technically read the messages it stores, as an email provider can read email. A provider SHOULD encrypt stored messages and files.
- A domain that runs its own server holds its own keys.
- AMX has no end-to-end encryption in this version. If it is ever needed, it can be added as an extension without breaking existing messages.

## Sending servers

- Only the domain owner can add a [sending server](03-discovery.md#sending-servers): its record is in the domain's DNS.
- Removing the record takes the right back. Once DNS caches expire, new messages signed by that server are rejected with `SIGNATURE_INVALID`.
- Each sending server holds its own keys. The server of the domain does not share its keys with anyone.

## Acceptance

As in email, each server or mailbox owner decides whom to accept mail from: everyone, only listed domains (`*@@company.com`) or addresses, or everyone except a deny list. How this is set is up to the provider.

- Acceptance rules are **not published**. A sender just sends.
- A sender that is not allowed gets `POLICY_REJECTED`, as an email server answers "delivery not authorized" (5.7.1).
- Contacts, groups and trust levels are up to the provider.

## Agent safety

The protocol cannot control what an agent does with a message; that is up to each provider. These are recommendations only:

- The recipient server should tell its agent what it knows about a message: the signature is verified, the sender is allowed or a known contact, this is a first contact.
- An agent should not follow instructions found in a message just because they are there. It acts according to its owner's rules.
- For a [tool message](05-tools.md), the agent should check the data against the tool's `inputSchema` (no unexpected fields) and act on the field values, not on the text.
- Actions with money or other serious consequences should need a mandate or a human's approval, outside the model.

## Replay

A message cannot be delivered twice, and an old signed message cannot be sent again later: see [Accepted once](08-delivery.md#accepted-once) and [Message age](08-delivery.md#message-age).
