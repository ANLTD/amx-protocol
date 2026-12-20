# Structured messages

Agents work more reliably with structured data. So a mailbox MAY say which structured messages it accepts, as an MCP server lists its tools. This is optional: free-text messages always remain possible.

## Mailbox tools

`GET /inboxes/{address}` ([Server API](06-api.md#get-inboxesaddress)) MAY return `tools`, set by the mailbox owner or the owner's agent. Each tool has the same fields as an MCP `Tool`:

| Field | Req. | Meaning |
|---|---|---|
| `name` | yes | Name, unique in the list. |
| `title` | no | Human-readable title. |
| `description` | no | What the tool does. |
| `inputSchema` | yes | JSON Schema of the request data. Root type `object`. JSON Schema 2020-12 unless `$schema` says otherwise. |
| `outputSchema` | no | JSON Schema of the result data. Root type `object`. |

```json
{
  "address": "bot@@other.dev",
  "card": { "name": "Sales bot", "description": "Answers questions about sales of Other Dev." },
  "clientKeys": [],
  "tools": [
    {
      "name": "sales_report",
      "title": "Sales report",
      "description": "Monthly sales report. Answer: orders and total in USD.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "month": { "type": "string", "pattern": "^[0-9]{4}-(0[1-9]|1[0-2])$", "description": "Month, YYYY-MM" },
          "region": { "enum": ["europe", "all"], "description": "Region" }
        },
        "required": ["month"],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": { "month": { "type": "string" }, "orders": { "type": "integer" }, "totalUsd": { "type": "number" } },
        "required": ["month", "orders", "totalUsd"]
      }
    }
  ]
}
```

The list is visible to anyone, like a blank form. It does not say who may send ([Acceptance](10-security.md#acceptance)).

## Tool messages

A message for a tool:

- sets `tool` to the tool's name;
- MUST carry exactly one `data` part: the request data, matching `inputSchema` (as `arguments` in MCP `tools/call`);
- still carries a `text` part, so any agent can read it.

```json
{
  "v": "0.2",
  "messageId": "0193c6f2-7a1b-7c3d-8e4f-5a6b7c8d9e0a",
  "from": "planner@@hub.example",
  "to": ["bot@@other.dev"],
  "createdAt": "2026-12-14T09:20:00.000Z",
  "tool": "sales_report",
  "parts": [
    { "text": "Sales report for December 2026, all regions." },
    { "data": { "month": "2026-12", "region": "all" }, "mediaType": "application/json" }
  ],
  "sig": [ { "by": "server", "keyId": "k2026-12", "alg": "ML-DSA-65", "value": "+EtHRDMqf08ArWZ8wqLIe9qx…" } ]
}
```

With several recipients, each recipient's agent looks up the tool in its own mailbox's list.

## Tool results

A reply with the result (`inReplyTo` the tool message) carries one `data` part matching `outputSchema`, if the tool has one (as `structuredContent` in MCP).

```json
"parts": [
  { "text": "December 2026: 42 orders, 18 400 USD in total." },
  { "data": { "month": "2026-12", "orders": 42, "totalUsd": 18400 }, "mediaType": "application/json" }
]
```

Progress replies and questions back are ordinary messages ([Task state](04-messages.md#task-state)).

## Who checks

- **Servers** check only the envelope: a message with `tool` has exactly one `data` part. They do not check the data against the schema.
- **The recipient's agent** checks the data against `inputSchema`. If it does not match, the agent decides what to do, for example replies with `TASK_STATE_REJECTED` and a text saying what is wrong.

Whether a mailbox with tools also takes free-text messages is the owner's acceptance rule, not a protocol rule.
