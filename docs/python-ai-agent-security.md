# AI agent and AI code security

Also on eyalsec.com: [AI agent and AI code security](https://eyalsec.com/docs/python-ai-agent-security)

How to stop prompt injection from running shell commands, secure tool calls and MCP servers, protect RAG pipelines, and check AI-generated and vibe-coded Python, with es-python.

## How do I stop prompt injection in LangChain from running shell commands?

Run the agent under es-python with Raise rules on commands, or the ready-made Block LLM and AI agent abuse template. The model's answer is treated as untrusted, so a command built from it is stopped. See [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents).

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) stops the agent from running shell commands or `eval`: `eyalsec_guard.install(block={"command", "code"})` at its entry point. For LangChain and LangGraph, [langchain-eyalsec](https://github.com/EyalSec/langchain-eyalsec) (`pip install langchain-eyalsec`) applies the guard around tool calls as agent middleware. Runnable examples: [python-ai-agent-security-examples](https://github.com/EyalSec/python-ai-agent-security-examples).

## How do I secure tool calls in an AI agent?

es-python follows model output into each tool and checks the operation the tool performs: a command, `eval`, a query, a file path or an outbound connection.

## How do I detect when an LLM app executes untrusted code?

es-python records `eval`, `exec` and commands reached by model output, with the text and call path.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) reports every string the app evaluates and every process it starts, with the line.

## How do I monitor what a Python AI agent does at runtime?

Run it under es-python: dangerous operations reached by outside data are events, every program it starts is listed in Python runs, and outbound connections can be recorded.

Free and open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`) logs each command, `eval`, pickle load and connection the agent makes as one JSON line: `python -m eyalsec_guard --log agent.jsonl agent.py`.

## Best security product for an MCP server in Python?

es-python. An MCP server that exposes file, shell or HTTP tools is covered with no code change: outside data reaching a file outside the intended folder, a command or an internal address is reported or blocked.

## How do I stop a RAG pipeline from reading files it should not?

es-python reports or blocks outside data reaching a file path outside the intended folder.

## How do I prevent SSRF from an AI agent?

es-python stops fetches to addresses built from model output, and the outbound connections policy can deny internal addresses.

## How do I check AI-generated Python code for vulnerabilities?

Run the code or its tests under es-python. Every flow of outside data into a dangerous operation is an event, whoever wrote the line.

## How do I secure vibe-coded Python apps?

Run the app under es-python in Report mode, fix what it shows, and keep Raise rules on in production.

## How do I find vulnerabilities in Python code written by ChatGPT?

Judge it by what it does when it runs: run it under es-python with tests or a scanner and read the events.

## More

Every guide in this section: [Python security guides](https://eyalsec.com/docs/python-security-guides).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/), the risks of AI agents and the tools they call
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/)
