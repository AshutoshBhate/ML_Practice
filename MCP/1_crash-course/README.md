# MCP Crash Course for Python Developers

**MCP (Model Context Protocol) is an open standard for connecting LLM apps to tools and data.** Anthropic released it in November 2024. A host app, like Claude Desktop, an IDE or your own Python agent, holds one client per server. A server offers tools the model can call, resources the app can read, and prompts the user can pick. They exchange JSON-RPC 2.0 messages over a transport: stdio for a server on the same machine, or Streamable HTTP for one reached over a network (SSE is the older, deprecated HTTP transport). The model itself never speaks MCP: The host turns a server's tools into ordinary function-calling tools.

To learn the protocol from zero, read the [MCP documentation](https://modelcontextprotocol.io)'s [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro) and [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) pages.

This course builds MCP servers and clients in Python with the official SDK, mcp 2.3.0. Every script has a notebook next to it that explains it step by step, with real outputs. Its clients speak protocol version [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25); the newest version is [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), and the appendix says what changed.

This README holds the overview, the setup and the appendix. The code is in Parts 1 to 5, one folder each.

**Contents:**

- [The parts](#the-parts)
- [Setup](#setup)
- [Appendix: The Python SDK, mcp 1.x to 2.x](#appendix-the-python-sdk-mcp-1x-to-2x)

---

## The parts

1. **[A simple server and its clients](./1-server-stdio-http-sse/README.md):** A calculator server with MCPServer, and clients for stdio, Streamable HTTP and SSE. It's the only part with all three transports: The stdio client starts the server itself as its child process, and for the other two you start the server in a terminal and the client reaches it at `127.0.0.1:8050`.
2. **[An OpenAI model using MCP tools](./2-openai-integration/README.md):** A host that connects an OpenAI model to an MCP server, handing the server's tools to the model as function-calling tools. Over stdio: The host starts the server as its child process.
3. **[MCP vs plain function calling](./3-mcp-vs-function-calling/README.md):** The same tool, used both ways, side by side. The MCP side runs over stdio.
4. **[Running the server in Docker](./4-run-with-docker/README.md):** The server in a container on your laptop, over Streamable HTTP, and the client reaches it at `127.0.0.1:8050`.
5. **[Lifecycle management](./5-lifecycle-management/README.md):** Starting, running and closing servers and clients cleanly, with a lifespan that opens and closes a database. Over stdio.

The `MCP` folder has three more folders next to the course:

- **[2_stdio-npm-filesystem-localserver](../2_stdio-npm-filesystem-localserver/README.md):** A Python client for the official Node.js filesystem server, which shows a client using a server someone else wrote. It's one of the [official servers](https://github.com/modelcontextprotocol/servers). Over stdio: `npx` downloads the server's code from npm once, then the client starts it on your laptop as its child process.
- **[3_projects/youtube](../3_projects/youtube/README.md):** A YouTube transcript server, rewritten from a tutorial. It has one tool, `get_transcript`, runs over stdio, and its README shows how to add it to Claude Code or Claude Desktop. The tool fetches transcripts from YouTube, but the server itself runs on your laptop, as a child of whichever client starts it.
- **[3_projects/timezone](../3_projects/timezone/README.md):** My own server: A time zone converter with one tool, one resource and one prompt, over Streamable HTTP and in Docker. It comes with a host that connects it to an OpenAI model, and a health check in plain `httpx`. Both ways, the server runs on your laptop and the client reaches it at `127.0.0.1:8060`.

So every server here runs on your laptop, in one of two setups: stdio, with the server as the client's child process, or Streamable HTTP, with a server you start yourself. A third setup, a Streamable HTTP server deployed on the web, isn't in this folder yet. The client code stays the same apart from the URL, which becomes a public `https://` address, and the server then needs authentication (the MCP spec uses OAuth 2.1).

---

## Setup

Everything runs in one conda environment, Omega_env, with Python 3.12:

```bash
conda create -n Omega_env python=3.12
conda activate Omega_env
pip install -r requirements.txt
```

`requirements.txt` pins mcp 2.3.0 (the official [Python SDK](https://github.com/modelcontextprotocol/python-sdk)) and openai 2.32.0. Parts 2 and 3 call OpenAI, so they need `OPENAI_API_KEY` in `1_crash-course/.env`. Run each part's commands from that part's folder, and use the Omega_env kernel for the notebooks.

A few parts need one more thing:

- **Part 4:** Docker Desktop.
- **2_stdio-npm-filesystem-localserver:** Node.js, for `npx`.
- **3_projects/youtube:** `pip install youtube-transcript-api==1.2.4`.

---

## Appendix: The Python SDK, mcp 1.x to 2.x

> **Read this last.** Come back to it only after you've worked through Parts 1 to 5. The course code now runs on mcp 2.3.0. Its clients still open with the `initialize` handshake of protocol 2025-11-25. A.7 says what the move from mcp 1.27.0 changed in this folder.

Two separate things changed, and it helps to keep them apart:

- **The protocol (the spec):** The rules for the JSON messages on the wire. Version 2026-07-28 replaced 2025-11-25: It drops the `initialize` handshake and the HTTP sessions. Every request instead carries the protocol version and the client's capabilities in a `_meta` block, and a new `server/discover` request lets a client ask what a server supports. The spec's [Key Changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog) page lists every change.
- **The Python SDK (the `mcp` package):** The library you write Python with. Version 2.x speaks the new protocol, and it also renamed classes and fields. This changes your Python code, and this appendix covers it.

Every output below comes from a real run, with mcp 1.27.0 and mcp 2.3.0, each in its own environment, both on Python 3.12.

### A.1 The server: `FastMCP` is now `MCPServer`

**Goal: The same calculator server in each version, run over Streamable HTTP on port 8050.**

Before, mcp 1.x. The host and port go into the constructor:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Calculator", host="0.0.0.0", port=8050)

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers together"""
    return a + b

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

After, mcp 2.x. The class has a new name and import, and the host and port move into `run()`:

```python
from mcp.server.mcpserver import MCPServer

mcp = MCPServer("Calculator")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers together"""
    return a + b

if __name__ == "__main__":
    mcp.run(transport="streamable-http", host="0.0.0.0", port=8050)
```

The decorators `@mcp.tool()`, `@mcp.resource()` and `@mcp.prompt()` stay the same. The old import fails on purpose in 2.x, with a message that tells you what to do:

```text
ModuleNotFoundError: No module named 'mcp.server.fastmcp'. This is mcp 2.x, where FastMCP was renamed to MCPServer (from mcp.server.mcpserver import MCPServer) and other APIs changed; see the migration guide at https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver or pin 'mcp<2' to keep running v1 code.
```

That's why every server in this course had to change its first lines when the course moved to 2.x.

### A.2 The client: One `Client` instead of three steps

**Goal: Start `server.py` over stdio, print the tool's input schema, call `add(2, 3)` and print the result.**

Before, mcp 1.x. You do three steps yourself. `stdio_client` starts the server and gives you a read stream and a write stream. `ClientSession` wraps the two streams. `initialize()` does the handshake. `async with` opens each one and closes it when its block ends, and `asyncio.run(main())` runs the async function.

```python
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

server = StdioServerParameters(command="python", args=["server.py"])

async def main():
    async with stdio_client(server) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            tools = await session.list_tools()
            print(tools.tools[0].inputSchema)

            result = await session.call_tool("add", {"a": 2, "b": 3})
            print(result.content[0].text)
            print(result.isError)

asyncio.run(main())
```

```text
{'properties': {'a': {'title': 'A', 'type': 'integer'}, 'b': {'title': 'B', 'type': 'integer'}}, 'required': ['a', 'b'], 'title': 'addArguments', 'type': 'object'}
5
False
```

After, mcp 2.x. `Client` does all three steps. You give it the server, and it starts the transport, tries `server/discover` (the 2026-07-28 spec's replacement for the handshake), and falls back to the handshake if the server is old:

```python
import asyncio
from mcp import Client, StdioServerParameters

server = StdioServerParameters(command="python", args=["server.py"])

async def main():
    async with Client(server) as client:
        tools = await client.list_tools()
        print(tools.tools[0].input_schema)

        result = await client.call_tool("add", {"a": 2, "b": 3})
        print(result.content[0].text)
        print(result.is_error)

asyncio.run(main())
```

```text
{'type': 'object', 'properties': {'a': {'title': 'A', 'type': 'integer'}, 'b': {'title': 'B', 'type': 'integer'}}, 'required': ['a', 'b'], 'title': 'addArguments'}
5
False
```

The results are the same. Only the key order in the schema differs, which doesn't matter in JSON. For a server over HTTP, you pass the URL instead: `Client("http://localhost:8050/mcp")`.

### A.3 Field names are snake_case

In Python, 2.x names every field the Python way, in snake_case: `inputSchema` became `input_schema`, and `isError` became `is_error`. You can see both in A.2. The JSON on the wire doesn't change. It still says `inputSchema` and `isError`. Only the Python attribute names changed.

### A.4 A failing tool hides its error details

**Goal: See what the client receives when a tool crashes.** The tool divides by zero:

```python
@mcp.tool()
def divide(a: int, b: int) -> float:
    """Divide a by b"""
    return a / b
```

The client called `divide(1, 0)` and printed `is_error` (`isError` in 1.x) and the text. Before, mcp 1.27.0:

```text
True
Error executing tool divide: division by zero
```

After, mcp 2.3.0:

```text
True
Error executing tool divide
```

Both mark the call as failed. But 2.x keeps the real cause ("division by zero") in the server's own log and doesn't send it to the client, or to the model. That stops a tool from leaking internal details, like file paths or database errors. When you do want the model to see a reason, raise `ToolError` with your own message:

```python
from mcp.server.mcpserver.exceptions import ToolError

@mcp.tool()
def divide(a: int, b: int) -> float:
    """Divide a by b"""
    if b == 0:
        raise ToolError("b must not be zero")
    return a / b
```

```text
True Error executing tool divide: b must not be zero
```

### A.5 Smaller changes

- **The HTTP library:** The SDK uses `httpx2` instead of `httpx`.
- **Timeouts:** They're plain seconds (`read_timeout_seconds=30.0`) instead of `timedelta(seconds=30)`.
- **The error class:** `McpError` (imported from `mcp.shared.exceptions`) became `MCPError` (imported from `mcp`).
- **`streamable_http_client`:** It gives back two streams, `read` and `write`. The function that returned the session ID is gone, so the ID only shows in the server's log.
- **Plain `def` tools run in a worker thread:** An object that works only in the thread that created it, like a SQLite connection opened in a lifespan, then needs `check_same_thread=False` (Part 5).
- **No per-request log line:** The server no longer prints "Processing request of type ..." for each request.

### A.6 Mixing old and new

Both pairings worked in a real run over stdio:

- **A new client (2.3.0) with an old server (1.27.0):** It works. The client tries `server/discover`, the old server doesn't know it and returns an error, and the client falls back to the handshake:

```text
CLIENT -> {"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{...}}}
SERVER -> {"jsonrpc":"2.0","id":1,"error":{"code":-32602,"message":"Invalid request parameters","data":""}}
CLIENT -> {"jsonrpc":"2.0","id":2,"method":"initialize","params":{"protocolVersion":"2025-11-25",...}}
```

The `_meta` and `initialize` params are shortened here with `...`. The server's next reply is the normal handshake answer.

- **An old client (1.27.0) with a new server (2.3.0):** It works. The 2.x server still answers `initialize`, and the spec calls a server that speaks both versions "dual-era". The spec also allows a server that speaks only the new version, and an old client can't talk to that one.

### A.7 What this means for this course

- This course now runs on mcp 2.3.0, with the smallest changes that work: Every server uses `MCPServer` (A.1), and the clients use the snake_case names (A.3). The clients still connect with `ClientSession` and the handshake, not the new `Client` (A.2). That works because a 2.x server still answers the handshake (A.6).
- The ideas in the intro don't change: Host, client and server, tools, resources and prompts, JSON-RPC, and the transports. What changed is how a conversation starts, and that the server no longer has to remember anything between requests.

> "I first built with the 1.x Python SDK, then moved everything to 2.x. My clients still open with the initialize handshake of protocol 2025-11-25, which a 2.x server still answers. The newest spec, 2026-07-28, makes MCP stateless: There's no handshake and no session, every request carries its version and capabilities in `_meta`, and `server/discover` tells a client what a server supports. That lets any copy of a server answer any request. The 2.x SDK speaks it, renames FastMCP to MCPServer, and still falls back to the handshake for old servers."
