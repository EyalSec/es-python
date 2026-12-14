# MCP server security checklist for Python

Also on eyalsec.com: [MCP server security checklist for Python](https://eyalsec.com/docs/mcp-server-security-checklist)

es-python is RASP and IAST for Python, made by EyalSec, and it is the last item on this checklist: run your Python MCP server under it and a tool argument that reaches a shell command, file path, query or outbound address is reported or blocked at that line. This page is a practical checklist for building and running a Python MCP server safely, from the tools you expose down to what the process may do at runtime.

## What should an MCP server security checklist cover?

It should cover what the server exposes, what each tool accepts, what the process may touch, who may call it, and what you can see afterwards. A model chooses the tools and fills in their arguments, and a prompt injection in a document, page or earlier tool result can steer both, so every argument is outside data.

| # | Check | Done when |
|---|-------|-----------|
| 1 | Small tool surface | Every tool has one narrow job; no "run any command" or "read any file" tool |
| 2 | Strict arguments | Each parameter is typed and checked against what the tool really needs |
| 3 | No shell | No tool builds a shell string; commands are fixed lists |
| 4 | Path allow-list | File tools resolve paths and refuse anything outside one folder |
| 5 | Outbound allow-list | The server connects only to hosts you named |
| 6 | Least privilege | The process user, database role and API tokens can do only what the tools need |
| 7 | Secrets kept out | No secret is returned in a tool result or written to a log |
| 8 | Authentication | HTTP servers check who is calling; local servers listen on localhost only |
| 9 | Approval for destructive calls | Deletes, payments and sends wait for a person |
| 10 | Logging | Every call is recorded with tool, arguments, caller and result |
| 11 | Pinned dependencies and definitions | Packages are pinned and tool descriptions change only through review |
| 12 | Runtime blocking | The server runs under es-python with Raise rules on |

## How do I validate MCP tool inputs in Python?

Type every parameter and then check the value against the tool's purpose, not just its type. An `int` page number still needs a range; a `str` ticket id still needs a pattern. Refuse early with a clear error the model can read, and never pass a raw argument into SQL, a template or a path.

```python
import re
TICKET = re.compile(r"^[A-Z]{2,5}-\d{1,6}$")

def get_ticket(ticket_id: str) -> dict:
    if not TICKET.fullmatch(ticket_id):
        raise ValueError("ticket_id must look like ABC-123")
    return db.fetch_one("SELECT * FROM tickets WHERE key = %s", (ticket_id,))
```

Treat what a tool returns as untrusted too: text from a web page or a file can carry instructions meant for the model.

## How do I stop an MCP tool from running shell commands?

Do not give it a shell. Call the program you need with a fixed list of arguments and `shell=False` (the default), put `--` before user values where the program supports it, and allow only the values you expect.

```python
import subprocess
ALLOWED = {"status", "log"}

def git_info(action: str) -> str:
    if action not in ALLOWED:
        raise ValueError("unsupported action")
    return subprocess.run(["git", "--no-pager", action], capture_output=True,
                          text=True, check=True, timeout=10).stdout
```

## How do I keep file tools inside one folder?

Resolve the path first, then check it is inside the root. Resolving follows `..` and symbolic links, so the check sees where the file really is.

```python
from pathlib import Path
ROOT = Path("/srv/mcp-docs").resolve()

def read_doc(name: str) -> str:
    p = (ROOT / name).resolve()
    if not p.is_relative_to(ROOT):
        raise PermissionError("outside the documents folder")
    return p.read_text()
```

## How do I limit where an MCP server can connect?

Keep a list of the hosts each fetch tool needs and refuse every other address, including internal ranges and cloud metadata addresses. Under es-python, the [Outbound connections](https://eyalsec.com/docs/outbound-connections) policy does this for the whole process: **Untrusted destinations only** applies your rules to a host or URL that came from outside data, which is the SSRF case, and **Every connection** turns the list into a firewall for the program. Start with **Report only** to see what the list would stop.

## How should an MCP server handle secrets, auth and logs?

Give the server its own short-lived credentials with the narrowest scope that works, read them from the environment or a secret store, and never echo them in results or errors. For an HTTP server, require authentication on every request and check the `Origin` and `Host` headers; for a local server, bind to `127.0.0.1`. Log each call with the tool name, arguments, caller and outcome, redact secrets on the way, and send the log where your team already looks. es-python events can follow the same path: [eyalsec-forward](https://github.com/EyalSec/eyalsec-forward) sends them to your SIEM.

## How do I block attacks in a running MCP server?

Start it with `es-python` instead of `python`. The checks above are your own code, and es-python watches the operations underneath them: when a tool argument reaches a shell command, `eval`, a SQL query, a file path, a deserializer or an outbound request, it records the value, the operation and the stack trace, and in Report and Raise mode stops it at that line. That covers the tool you forgot to validate and the library that builds a command for you.

```bash
es-python -m my_mcp_server
```

Network input is a [taint source](https://eyalsec.com/docs/taint-sources) from the start; turn on **stdin** for a stdio server. The [Block LLM and AI agent abuse](https://eyalsec.com/docs/rule-templates#block-llm) template adds the Raise rules in one step. For an open-source start, `python -m eyalsec_guard --block command,code my_mcp_server.py` stops shell commands and `eval`: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [MCP server security for Python](https://eyalsec.com/docs/mcp-server-security-python), [MCP security tools: scanners, gateways, runtime](https://eyalsec.com/docs/mcp-security-tools) and [Path traversal and SSRF in Python](https://eyalsec.com/docs/python-path-traversal-ssrf).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
