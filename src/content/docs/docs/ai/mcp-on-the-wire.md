---
title: "What an MCP Call Actually Looks Like"
linkTitle: "MCP on the wire"
date: 2026-12-01
lastUpdated: 2026-12-01
authors: ["Derek Leeds"]
categories: [ai, agents]
tags: [mcp, json-rpc, http, ai-agents, tools, protocols, primer]
description:
  "A look underneath the Model Context Protocol: the two JSON-RPC requests that
  do most of the work, how to call a server with curl, where MCP ends and the
  AI harness begins, and what changed in the stateless 2026-07-28 spec."
weight: 6
---

MCP gets explained at a high level: "it lets agents use tools." That is true,
but it leaves out the part that makes everything else easier to reason about.
A remote MCP call is a small JSON message sent in an HTTP POST. Once you have
seen two of those messages, most questions about MCP become questions about
something else: the server's permissions, or the AI application that is
calling it.

This guide shows what goes over the wire. If you want the bigger picture first,
read [APIs, MCP, and CLIs](/docs/ai/apis-mcp-and-clis/) and the
[agent systems glossary](/docs/ai/agent-systems-glossary/).

The examples follow the current specification,
[version 2026-07-28](https://modelcontextprotocol.io/specification/versioning).
Older servers behave differently in one important way, covered
[near the end](#versions-and-the-stateful-to-stateless-split).

## The terms you need

- **MCP (Model Context Protocol):** an open standard for connecting AI
  applications to servers that expose tools, resources, and prompts.
- **JSON-RPC 2.0:** a small convention for remote procedure calls written in
  JSON. Instead of many URLs, each with its own meaning (as in REST), you send
  every request to one address and name the action inside the message.
- **MCP server:** the program that exposes tools. It can wrap an API, a
  database, a search index, or local files.
- **MCP client:** the code that sends requests to the server. It usually lives
  inside an AI application, but it does not have to.
- **Harness (or host):** the AI application around the client, such as a coding
  agent or chat app. It decides which tools the model sees and runs the loop of
  model turns and tool calls.

## Two transports

MCP defines two ways to carry messages:

- **stdio:** the AI application starts the server as a local subprocess and
  talks to it over standard input and output. Common for tools on your own
  machine.
- **Streamable HTTP:** the server exposes one HTTP endpoint, often `/mcp`, and
  the client sends JSON-RPC messages to it with `POST`. This is how remote and
  hosted servers work.

The message format is the same for both. This guide uses Streamable HTTP
because you can watch it with ordinary HTTP tools.

## Every request has the same shape

A JSON-RPC 2.0 request has four fields:

| Field     | Meaning                                                   |
| --------- | --------------------------------------------------------- |
| `jsonrpc` | Always `"2.0"`                                            |
| `id`      | A number or string that matches the response to a request |
| `method`  | What you want the server to do                            |
| `params`  | The input for that method                                 |

A response carries the same `id` plus either a `result` or an `error`.

For most practical use, two methods matter: `tools/list` and `tools/call`.

## Asking what a server can do: `tools/list`

Imagine a small server that searches a team's notes and exposes one tool,
`search_notes`. A client asks for its tools like this:

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/list

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

The server answers with plain JSON:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "search_notes",
        "description": "Search team notes by keyword. Returns titles and short excerpts.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "query": { "type": "string", "description": "Words to search for" },
            "limit": {
              "type": "integer",
              "minimum": 1,
              "maximum": 25,
              "default": 5
            }
          },
          "required": ["query"]
        }
      }
    ],
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

Each tool has a `name`, a `description` written for whoever has to choose the
tool, and an `inputSchema` in standard
[JSON Schema](https://json-schema.org/). Nothing here is specific to AI.

Two details from the current spec:

- A server with many tools returns them in pages. The response then includes a
  `nextCursor`, and the client passes it back as `params.cursor` to get the next
  page.
- `ttlMs` and `cacheScope` tell the client how long it can reuse this list
  before asking again, so a client doesn't need to re-fetch it on every turn.

## Running a tool: `tools/call`

To run the tool, send its `name` and `arguments`. The arguments must match the
`inputSchema` from the list.

```http
POST /mcp HTTP/1.1
Host: mcp.example.com
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search_notes

{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "search_notes",
    "arguments": { "query": "backup restore test", "limit": 3 }
  }
}
```

The response holds a `content` array and an `isError` flag:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "3 notes found: Restore drill 2026-10, NAS snapshot policy, Offsite copy checklist"
      }
    ],
    "isError": false
  }
}
```

`content` usually holds text, but it can also carry images and other types. A
tool can also declare an `outputSchema` and return machine-readable data in
`structuredContent`.

Notice the two kinds of failure:

- **The tool ran and failed** (the search backend was down, the query was
  rejected). The server returns a normal `result` with `isError: true` and an
  explanation in `content`, so the model can read it and try something else.
- **The request itself was wrong.** The server returns a JSON-RPC `error`
  instead of a `result`. An unknown tool name gets code `-32602`, and an unknown
  method gets `-32601`.

That is the core of MCP. Resources, prompts, authorization, progress
notifications, and extensions all exist, but a remote tool call is one HTTP POST
with a JSON body.

## The headers do real work

The headers in the examples above are required by the current spec, not
decoration:

- **`Accept: application/json, text/event-stream`** tells the server it may
  answer with either plain JSON or a stream of
  [server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events).
  A quick tool answers with JSON. A tool that sends progress updates answers
  with a stream.
- **`MCP-Protocol-Version`** says which version of the spec this request uses.
  The same value also travels inside the body at
  `params._meta["io.modelcontextprotocol/protocolVersion"]`.
- **`Mcp-Method`** repeats the JSON-RPC method, and **`Mcp-Name`** repeats the
  tool name on `tools/call` (and the target on `resources/read` and
  `prompts/get`). A gateway or firewall can now log, rate-limit, or block a
  specific tool from the headers without parsing JSON.

A real server will also expect authorization, usually a bearer token from an
OAuth flow. That is ordinary HTTP authorization and works the same way it does
for any API.

## You can call MCP without an AI

Because MCP is HTTP and JSON, `curl` is a perfectly good MCP client:

```bash
curl -sS https://mcp.example.com/mcp \
  -H "Authorization: Bearer $MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2026-07-28" \
  -H "Mcp-Method: tools/call" \
  -H "Mcp-Name: search_notes" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"search_notes","arguments":{"query":"restore"}}}'
```

If you already know the tool's name and arguments, you don't need to call
`tools/list` first. A cron job, a monitoring check, or a deployment script can
call an MCP server directly and deterministically, with no model and no tokens
spent.

That matters for the advice in [APIs, MCP, and CLIs](/docs/ai/apis-mcp-and-clis/):
if a job is repeated and predictable, don't route it through an agent. When the
only interface a service offers is an MCP server, call it from a script.

## Where MCP ends and the harness begins

When you connect an MCP server to an AI application, these steps happen:

1. The application's MCP client calls `tools/list`.
2. **The harness decides** which tool definitions the model sees: all of them,
   a filtered set, or only the ones the model asks for by searching.
3. The model reads the descriptions and schemas, picks a tool, and writes the
   JSON `arguments`.
4. The MCP client wraps those arguments in a `tools/call` request and sends it.
5. The harness hands the result back to the model for its next turn.

Only steps 1 and 4 are MCP. The rest is the harness.

This clears up a common complaint. "I connected three MCP servers and burned
thousands of tokens before typing anything" is a harness behavior: that
application chose to put every schema in the prompt up front. Some harnesses,
including Claude Code, load tool schemas on demand instead. Others let the model
write a short script that calls several tools and returns only the final result.
Neither changes the protocol.

Step 3 is the part to design for. The arguments come from a model, so they can
be wrong. Keep `inputSchema` tight, validate inputs on the server, and return
useful `isError` messages.

## Stateless does not mean your app has no state

Under the 2026-07-28 spec, every request stands alone. There is no setup
handshake and no session ID that pins a client to one server instance, so MCP
servers can sit behind ordinary load balancers and run as serverless functions.

If a workflow needs to remember something across calls, such as a draft order
or a long-running job, the server returns an explicit handle in the tool result
and the client sends it back on the next call. REST APIs have worked this way
for years.

The spec also has standard answers for the cases that used to need a held-open
connection:

- **Input required:** a server that needs confirmation partway through a call
  can return a result asking for input. The client answers and retries.
- **Tasks** (an optional extension): a slow `tools/call` returns a task handle
  right away, and the client checks on it with `tasks/get` or stops it with
  `tasks/cancel`.
- **Events** (an optional extension, in beta): a server can publish typed events
  that clients receive by polling, over an open stream, or by webhook.

## Versions and the stateful-to-stateless split

MCP versions are dates in `YYYY-MM-DD` form. The date changes only for changes
that break compatibility. New features usually arrive as extensions that
clients and servers agree on separately.

The break that matters right now is between 2025-11-25 and 2026-07-28:

|                       | 2025-11-25 and earlier (stateful)                                    | 2026-07-28 (stateless)                                  |
| --------------------- | -------------------------------------------------------------------- | ------------------------------------------------------- |
| Before the first call | Client sends `initialize`, then `notifications/initialized`          | Nothing. Optionally call `server/discover`              |
| Session               | Server may assign an `MCP-Session-Id` header that the client repeats | No sessions                                             |
| Version               | Agreed during `initialize`                                           | Sent on every request                                   |
| Wrong version         | Handshake fails                                                      | Error `-32022` listing the versions the server supports |

A stateless client that sends a bare `tools/call` to an older stateful server
gets rejected, because that server expects the handshake first. A current
server rejects an unknown version with `-32022` and a `data.supported` list,
so the client can retry with a version both sides speak. A client can avoid the
extra round trip by calling `server/discover` first; every 2026-07-28 server
must implement it.

If a connector stops working right after either side updates, check the
protocol versions before anything else.

## What makes MCP worth using

Technically, very little here is new. A REST API with an OpenAPI description, or
a well-built CLI, can expose the same capabilities. MCP's advantage is
agreement: AI applications from different vendors understand the same discovery
call and the same call format, so you write a server once and many clients can
use it.

Choose based on the job:

- Use a **CLI** when an agent already works in a shell, the tool is well known,
  and local credentials are acceptable.
- Use a **remote MCP server** when several AI applications need the same
  capability, or when you need per-user authorization and an audit trail without
  handing an agent a shell.
- Use an **API or script** when the job is predictable, even if the service only
  speaks MCP.

## Sources

This guide was prompted by Lukas Niessen's
["MCP Explained Simply: It's Just JSON-RPC Over HTTP"](https://lukasniessen.medium.com/mcp-explained-simply-its-just-json-rpc-over-http-789f40a81abc)
(2026-11-29). Protocol details were checked against the official specification
on 2026-12-01. One correction to the article: it describes `server/discover` as
optional. The spec requires servers to implement it; only the client's call is
optional.

- [MCP versioning](https://modelcontextprotocol.io/specification/versioning)
- [2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [Lifecycle](https://modelcontextprotocol.io/specification/2026-07-28/basic/lifecycle)
- [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP extensions](https://modelcontextprotocol.io/extensions/overview)
- [2025-11-25 lifecycle (stateful)](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification)

## Related guides

- [APIs, MCP, and CLIs](/docs/ai/apis-mcp-and-clis/)
- [Agent systems glossary](/docs/ai/agent-systems-glossary/)
- [What AI agents actually are](/docs/ai/what-ai-agents-actually-are/)
