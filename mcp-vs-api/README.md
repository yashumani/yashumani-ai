# MCP vs API — the difference, decoded

**The one-line version:** an API is an interface built for developers — one
custom integration per service, with every call decided in code ahead of
time. MCP (Model Context Protocol) is a protocol built for models — one
client speaks to any MCP server, the tools are discovered at runtime with
their schemas, and the model chooses the calls. And MCP does not replace
APIs: MCP servers are usually built on top of them.

## What an API is

An application programming interface is a contract between two pieces of
software. The service publishes endpoints; your code calls them in the
format the service defines.

- **Built for developers.** A human reads the docs, maps the payloads,
  handles auth, and writes the integration.
- **One custom integration per service.** Every API is unique — its own
  endpoints, parameter formats, and authentication. Five services means
  five adapters.
- **The calls are decided in code, ahead of time.** Which endpoint gets
  called, with what arguments, is fixed when the program is written. If
  the API changes, a developer updates the client.

## What MCP is

The Model Context Protocol is an open standard Anthropic open-sourced on
**November 25, 2024**, "for connecting AI assistants to the systems where
data lives" — content repositories, business tools, development
environments. Anthropic's framing of the problem it solves: *"Every new
data source requires its own custom implementation, making truly
connected systems difficult to scale."*

The architecture is client–server:

- An **MCP host** (an AI application — Claude, ChatGPT, an IDE) runs one
  **MCP client** per server connection.
- An **MCP server** exposes capabilities in a standard shape. Servers
  offer three primitives:
  - **Tools** — executable functions the model can invoke (file
    operations, API calls, database queries).
  - **Resources** — data that provides context (file contents, database
    records, API responses).
  - **Prompts** — reusable templates that structure interactions.

The docs' own analogy: MCP is a **USB-C port for AI applications** — one
standardized way to connect, instead of a different cable for every
device.

## The difference that matters: discovery

Each primitive has a discovery method — `tools/list`, `resources/list`,
`prompts/list`. When a client connects, it can list what a server offers,
hand that list to the model, and execute the calls the model chooses
(`tools/call`). The listings are dynamic: add a tool to the server and
every connected client can see it on the next list — no client update,
no redeploy.

That is the inversion. With an API, the knowledge of what can be called
lives in your code, written by a developer in advance. With MCP, the
knowledge of what can be called travels with the server, in machine-
readable form, and the model reads it at runtime.

As Martin Keen (IBM Technology) puts it in the clip in the post: an MCP
client can simply ask a server *"hey, what can you do?"* — and get back a
description of every available function. A traditional REST API exposes
no equivalent runtime discovery mechanism; when new endpoints are added,
the client needs to be updated by a developer.

## Side by side

| | API | MCP |
|---|---|---|
| **Built for** | Developers (programs talking to programs) | Models (an AI application and its tools) |
| **Integration** | One custom integration per service | One protocol — any MCP server |
| **Who decides the call** | The developer, in code, ahead of time | The model, at runtime |
| **Discovery** | Docs, read by a human in advance | Runtime — the server lists its tools, with schemas |
| **Underneath** | The service itself | Usually an API — the server wraps it |

## The nuance: MCP sits on top of APIs

MCP does not kill the API, and it does not compete with it. In many
cases an MCP server is essentially a wrapper around an existing API,
translating between the MCP format and the service's native interface.
The GitHub MCP server, for example, exposes high-level tools as MCP
primitives and internally translates each tool call into the
corresponding GitHub REST API request.

So the layers are: the **API** does the work underneath; **MCP**
standardizes the layer the model sees — discovery, schemas, and runtime
choice. "MCP vs API" is really "MCP on top of API."

## And the layer is still moving: Code Mode

Even the way models *consume* MCP is evolving. The original pattern is
one tool call at a time, with every tool definition loaded into the
model's context. Cloudflare's **Code Mode** (September 2025) takes the
opposite route: the server's schema is converted into a TypeScript API,
and the model writes one program that chains the calls inside a sandbox
— only the results it needs come back. Anthropic shipped the same
pattern as **Programmatic Tool Calling** (November 2025).

Note what did not change: Code Mode's tools are themselves MCP tools,
served by an MCP server. The consumption pattern evolves; the protocol
stays. That is the tell that MCP is a layer, not a feature.

## Sources

- Anthropic — *Introducing the Model Context Protocol* (Nov 25, 2024):
  https://www.anthropic.com/news/model-context-protocol
- MCP documentation — *What is the Model Context Protocol?*:
  https://modelcontextprotocol.io/docs/getting-started/intro
- MCP documentation — *Architecture overview* (participants, primitives,
  discovery): https://modelcontextprotocol.io/docs/learn/architecture
- Martin Keen, IBM Technology — *MCP vs API: Simplifying AI Agent
  Integration with External Data* (the clip in the post):
  https://www.youtube.com/watch?v=7j1t3UZA1TY
- Cloudflare — *Code Mode: the better way to use MCP* (Sep 26, 2025)

*From the Decoded Series on
[@yashumani.ai](https://www.instagram.com/yashumani.ai) — AI, decoded,
with evidence.*
