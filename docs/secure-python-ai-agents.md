# Securing Python AI agents

Also on eyalsec.com: [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents)

AI agents built with LangChain, LlamaIndex, CrewAI, AutoGen, the OpenAI and Anthropic SDKs, or MCP servers act on text a model produced, and that text can be steered by a prompt injection hidden in a web page, a document or a user message. This page explains how to stop a prompt injection from becoming a shell command, a file read or an internal request, and how to check AI-written Python code, with es-python.

## Why prompt injection becomes code execution

A model's answer is outside data. If an agent passes it to a tool that runs a shell command, executes Python, queries a database, opens a file or fetches a URL, a prompt injection becomes command injection, code injection, SQL injection, path traversal or SSRF. Guardrails on the prompt help; the place to stop the damage for certain is the operation the tool performs.

## How es-python secures agent tool calls

The model's answer arrives over the network, so es-python treats it as untrusted, like a request. It follows that text through your agent framework into the tool, and when it reaches a command, `eval`/`exec`, a query, a file path, a deserializer, a template or an outbound connection, it records an event with the call path. In Report and Raise mode it stops the operation.

The ready-made [Block LLM and AI agent abuse](https://eyalsec.com/docs/rule-templates#block-llm) template does this in one step for services that run model output: it blocks every command started from the answer, code evaluation, unsafe YAML and deserialization, server-side templates, SQL through every driver, Cypher, XPath, MongoDB and Redis injection, and fetches to internal addresses. [Outbound connections](https://eyalsec.com/docs/outbound-connections) limits where an agent's fetch tools can connect, and [Python runs](https://eyalsec.com/docs/python-runs) lists every program an agent started, with its full command line.

Open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) stops an agent from running shell commands or `eval` on model output. For LangChain and LangGraph, [langchain-eyalsec](https://github.com/EyalSec/langchain-eyalsec) (`pip install langchain-eyalsec`) applies the guard around tool calls as agent middleware. Runnable examples: [python-ai-agent-security-examples](https://github.com/EyalSec/python-ai-agent-security-examples).

## RAG pipelines and MCP servers

A retrieval pipeline that reads documents from user-chosen paths, and an MCP server that exposes file, shell or HTTP tools, are covered the same way: switch on the sources that carry outside data (network input, files, standard input) and es-python reports any of it reaching a file outside the intended folder, a command or an internal address.

## Checking AI-generated Python code

Code from Copilot, ChatGPT, Claude or Cursor, and "vibe-coded" applications, should be judged by what it does when it runs. Run the application or its tests under es-python: every place where outside data reaches a dangerous operation is an event, whoever wrote the line. See [The problems es-python solves](https://eyalsec.com/docs/problems-we-solve#ai).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/), the risks of AI agents and the tools they call
- [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks

Related guides: [LangChain human-in-the-loop and shell safety](https://eyalsec.com/docs/langchain-human-in-the-loop-security), [Using AI to find vulnerabilities in Python code](https://eyalsec.com/docs/ai-find-python-vulnerabilities), [AI code review, pentests and runtime proof](https://eyalsec.com/docs/ai-review-vs-pentest-vs-runtime).
