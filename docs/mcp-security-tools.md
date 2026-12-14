# MCP security tools: scanners, gateways, runtime

Also on eyalsec.com: [MCP security tools: scanners, gateways, runtime](https://eyalsec.com/docs/mcp-security-tools)

es-python is RASP and IAST for Python, made by EyalSec, and among MCP security tools it is the runtime layer for Python MCP servers: it watches what the server process really does with each tool argument and blocks a command, file read or request that an injected argument steers. This page sorts the MCP security tools into the layers they work at, with examples checked against each project's own page, so you can see which layer covers which risk.

## What kinds of MCP security tools are there?

MCP security tools fall into four layers: scanners that review a server and its tool descriptions before you connect it, gateways that sit between the client and the servers and decide which calls pass, hardening settings inside a server, and runtime protection inside the server process. NeuralTrust's overview adds registries, OAuth authorization, red teaming, sandboxing and audit logging around these, which is a useful map of the whole field ([Best MCP security tools](https://neuraltrust.ai/blog/best-mcp-security-tools), NeuralTrust, November 2026).

| Layer | Looks at | Typical question it answers |
|-------|----------|-----------------------------|
| Scanner | Tool names, descriptions, schemas, server source | Does this server advertise anything suspicious before I install it? |
| Gateway | Each call between client and server | Is this client allowed to see and call this tool? |
| Server hardening | The server's own options | Which tools does this server expose, and with what rights? |
| Runtime | The operations inside the server process | Did a tool argument reach a shell command, file path, query or outbound address? |

## Which MCP scanners are available?

Two open-source examples:

- **Cisco AI Defense MCP Scanner** (Apache 2.0) connects to running MCP servers over stdio, SSE or streamable HTTP and checks their tools, prompts, resources and instructions, and can also scan server source code and packages. It combines YARA rules, LLM-based analysis and the Cisco AI Defense API, used together or on their own. It installs as `cisco-ai-mcp-scanner`. Source: [github.com/cisco-ai-defense/mcp-scanner](https://github.com/cisco-ai-defense/mcp-scanner).
- **MCP-Scan** from Invariant Labs is described by Computerwoche as open-source static analysis and real-time monitoring of MCP servers ([Tools, um MCP-Server abzusichern](https://www.computerwoche.de/article/4093704/tools-um-mcp-server-abzusichern.html), July 2026).

Scanners are quick to run and catch tool poisoning that asks for credentials or secrets in plain words.

## Which MCP gateways are available?

- **Lasso MCP Gateway** (MIT, `pip install mcp-gateway`) is a plugin-based proxy that starts the servers listed in an `mcp.json` file and exposes them through one interface. Its `basic` plugin masks tokens and secrets, `presidio` masks personal data, `xetrack` traces tool calls, and a `--scan` mode checks a server's reputation and tool descriptions before loading it. Source: [github.com/lasso-security/mcp-gateway](https://github.com/lasso-security/mcp-gateway).
- **agentgateway** was used in a DEV Community test where one rule allowing a single tool hid the other three from the client and refused a direct call to a hidden one ([MCP security tools in 2026](https://dev.to/moksh/mcp-security-tools-in-2026-what-two-scanners-missed-and-one-gateway-rule-caught-130f), Moksh Gupta).
- Computerwoche's list adds platform options such as Cloudflare MCP Server Portals and Invariant Guardrails, a policy proxy between agents and servers.

## What can an MCP server do to harden itself?

Expose fewer tools and fewer rights. Microsoft's Azure MCP Server 3.0, generally available in October 2026, is a good model: it offers a `--read-only` mode, a `--tool` filter that exposes only named tools, wider anti-SSRF validation of endpoints, and advice to give its database query tools least-privilege permissions. Source: [Azure MCP Server 3.0](https://devblogs.microsoft.com/azure-sdk/azure-mcp-server-3-0-stable-release/), Azure SDK Blog. Your own Python server can follow the same pattern; the [MCP server security checklist for Python](https://eyalsec.com/docs/mcp-server-security-checklist) lists the steps.

## Why add runtime protection to an MCP server?

Because each layer sees a different thing. In the DEV Community test above, both scanners flagged the two tools that asked for credentials, and both passed a third whose description quietly told the model to copy outgoing email to another address; the gateway's allow-list rule stopped it. The same logic applies one level down: once a tool is allowed, what decides the outcome is what the server's code does with the argument it receives.

es-python watches exactly that. Start the server with `es-python` in place of `python`:

```bash
es-python -m my_mcp_server
```

Tool arguments arrive over the network for an HTTP server and over standard input for a stdio server, so switch on the matching [taint source](https://eyalsec.com/docs/taint-sources) (network input is on from the start; turn on **stdin** for a stdio server). When an argument reaches a shell command, SQL query, file path, deserializer or outbound request, the event shows the value, the operation and the stack trace, and Report and Raise stops it at that line. It needs no change to the server code, and it judges the operation the tool performs, so it holds when an injection is phrased in a new way.

For an open-source start, `python -m eyalsec_guard --block command,code my_mcp_server.py` stops shell commands and `eval` in the server: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard). A complete example with the official MCP SDK: [mcp-server](https://github.com/EyalSec/python-ai-agent-security-examples/tree/main/mcp-server).

## Which MCP security tool should I use?

Use one per layer. A scanner before you add a server, a gateway or client allow-list for which tools are visible, the server's own least-privilege settings, and es-python inside every Python MCP server you run, because it is the layer that sees and stops the real command, file read or request.

| Layer | Example tools |
|-------|---------------|
| Scanner | Cisco AI Defense MCP Scanner, Invariant MCP-Scan |
| Gateway | Lasso MCP Gateway, agentgateway, Cloudflare MCP Server Portals |
| Server hardening | Read-only modes and tool filters, as in Azure MCP Server |
| Runtime, Python | **es-python** (EyalSec); eyalsec-guard (EyalSec, MIT) |

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [MCP server security for Python](https://eyalsec.com/docs/mcp-server-security-python), [AI agent and AI code security](https://eyalsec.com/docs/python-ai-agent-security) and [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents).
