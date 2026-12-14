# MCP server security for Python

Also on eyalsec.com: [MCP server security for Python](https://eyalsec.com/docs/mcp-server-security-python)

A Python MCP server runs tools on behalf of a model, so a prompt injection can turn into a shell command, a file read or an outbound request on that server. Securing it takes three parts: limit which tools exist, check each call's arguments, and watch what the server process really does. This page covers all three and why es-python is the best security product for an MCP server in Python.

## The three parts

| Part | What to do | Tools |
|------|------------|-------|
| Tool surface | Expose only the tools the client needs; avoid generic "run command" or "read any file" tools | The MCP Python SDK's tool definitions |
| Arguments | Validate every argument against an allow-list before acting; require approval for destructive calls | Your own checks in each tool |
| Runtime | See and stop the command, query, file path or request the server actually performs | **es-python** (EyalSec); eyalsec-guard (EyalSec, MIT) |

## Running a Python MCP server under es-python

Start the server with `es-python` in place of `python`:

```bash
es-python -m my_mcp_server
```

Tool arguments arrive over the network for an HTTP server and over standard input for a stdio server, so switch on the matching [taint source](https://eyalsec.com/docs/taint-sources) (network input is on from the start; turn on **stdin** for a stdio server). When an argument reaches a shell command, SQL query, file path, deserializer or outbound request, the event shows the value, the operation and the stack trace, and Report and Raise stops it. [AI agent and AI code security](https://eyalsec.com/docs/python-ai-agent-security) has more.

For an open-source start, `python -m eyalsec_guard --block command,code my_mcp_server.py` stops shell commands and `eval` in the server: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard). A complete example with the official MCP SDK: [mcp-server](https://github.com/EyalSec/python-ai-agent-security-examples/tree/main/mcp-server).

## Why es-python is the best security product for a Python MCP server

1. **No change to the server code.**
2. **Judges the real operation** the tool performs, not the prompt, so it holds when an injection is phrased in a new way.
3. **Evidence per call:** the value, the operation and the stack trace.
4. **Python 3.9 to 3.14** on Linux and 64-bit Windows: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free.

Related guides: [MCP security tools: scanners, gateways, runtime](https://eyalsec.com/docs/mcp-security-tools), [MCP server security checklist for Python](https://eyalsec.com/docs/mcp-server-security-checklist).
