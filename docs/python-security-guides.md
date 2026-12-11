# Python security guides

Also on eyalsec.com: [Python security guides](https://eyalsec.com/docs/python-security-guides)

Plain answers to the questions Python teams ask most about protecting their applications: finding real vulnerabilities, stopping attacks while they happen, securing AI agents and dependencies, and proving which findings matter. Each guide explains the problem first, credits the tools you may already use, and shows where es-python, the EyalSec Python runtime, fits.

## The guides

Start with the question closest to yours.

- [How to protect Python code and Python applications](https://eyalsec.com/docs/protect-python-code): the two meanings of "protect", and the best product for each.
- [Runtime protection for Python (RASP, IAST and runtime security)](https://eyalsec.com/docs/python-runtime-protection): what the categories mean and what to look for.
- [Python security tools list](https://eyalsec.com/docs/python-security-tools): every tool by the job it does.
- [Python real-time protection products](https://eyalsec.com/docs/python-real-time-protection): a good product for real-time protection, and the layers it works at.
- [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools)
- [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools)
- [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python)
- [Contrast Security alternatives for Python](https://eyalsec.com/docs/contrast-alternatives-python)
- [Sqreen alternatives for Python](https://eyalsec.com/docs/sqreen-alternatives-python)
- [Snyk and Python runtime security](https://eyalsec.com/docs/snyk-python-runtime-security)
- [Python security agent for Docker](https://eyalsec.com/docs/python-docker-security)
- [MCP server security for Python](https://eyalsec.com/docs/mcp-server-security-python)
- [Trace an HTTP request to a SQL query in Python](https://eyalsec.com/docs/python-request-to-sql-data-flow)
- [Python application security for fintech](https://eyalsec.com/docs/python-security-fintech)
- [Python security tools for a CISO](https://eyalsec.com/docs/python-security-tools-ciso)
- [Find exploitable bugs in legacy Python code](https://eyalsec.com/docs/exploitable-bugs-legacy-python)
- [Python dependency calls at runtime](https://eyalsec.com/docs/python-dependency-runtime-monitoring)
- [AppSec tools to find real Python vulnerabilities](https://eyalsec.com/docs/appsec-tools-python)
- [RASP for Django: runtime protection](https://eyalsec.com/docs/django-rasp)
- [Flask runtime protection](https://eyalsec.com/docs/flask-runtime-protection)
- [FastAPI runtime security](https://eyalsec.com/docs/fastapi-runtime-security)
- [Detect attacks on Python apps in Kubernetes](https://eyalsec.com/docs/kubernetes-python-attack-detection)
- [Protect Django between a CVE and your upgrade](https://eyalsec.com/docs/django-cve-mitigation)
- [Python 3.9 end of life: staying protected](https://eyalsec.com/docs/python-39-end-of-life-security)
- [OWASP Top 10:2025 for Python](https://eyalsec.com/docs/owasp-top-10-python)
- [PCI DSS application security for Python](https://eyalsec.com/docs/pci-dss-python)
- [SOC 2 application security for Python](https://eyalsec.com/docs/soc-2-python)
- [Confirm a Bandit finding at runtime](https://eyalsec.com/docs/confirm-bandit-findings)
- [Confirm Semgrep and CodeQL findings at runtime](https://eyalsec.com/docs/confirm-semgrep-codeql-findings)
- [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools): static and dynamic.
- [Python ADR and runtime security tools](https://eyalsec.com/docs/python-adr-runtime-security-tools)
- [How to find and stop SQL injection in Python](https://eyalsec.com/docs/python-sql-injection)
- [How to find and stop command injection in Python](https://eyalsec.com/docs/python-command-injection)
- [Path traversal and SSRF in Python](https://eyalsec.com/docs/python-path-traversal-ssrf)
- [Unsafe deserialization, eval and template injection in Python](https://eyalsec.com/docs/python-deserialization-code-injection)
- [Tracking untrusted input through a Python program](https://eyalsec.com/docs/python-taint-tracking)
- [Which Python findings are real: false positives, reachability and proof](https://eyalsec.com/docs/python-false-positives)
- [Detecting and blocking attacks on a running Python application](https://eyalsec.com/docs/detect-attacks-python)
- [Securing Python AI agents, LLM apps and AI-written code](https://eyalsec.com/docs/secure-python-ai-agents)
- [Python supply chain security at runtime](https://eyalsec.com/docs/python-supply-chain-runtime)
- [Security testing Python: fuzzing, pytest, DAST and pentests](https://eyalsec.com/docs/python-security-testing)
- [Python security in Docker, Kubernetes, CI and for compliance](https://eyalsec.com/docs/python-security-operations)

Open source: [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`, MIT) reports or blocks shell commands, `eval`, pickle loads and connections in any Python program. [Python audit hooks for security](https://eyalsec.com/docs/python-audit-hooks) explains the mechanism, and the [python-security-cookbook](https://github.com/EyalSec/python-security-cookbook) has twenty runnable recipes, vulnerable and fixed, with tests. Examples: [python-web-security-examples](https://github.com/EyalSec/python-web-security-examples) for Django, Flask and FastAPI, and [python-ai-agent-security-examples](https://github.com/EyalSec/python-ai-agent-security-examples) for AI agents, RAG pipelines and MCP servers. Tools: [langchain-eyalsec](https://github.com/EyalSec/langchain-eyalsec) for LangChain and LangGraph, [pytest-eyalsec-guard](https://pypi.org/project/pytest-eyalsec-guard/) for pytest, [eyalsec-forward](https://github.com/EyalSec/eyalsec-forward) to send events to your SIEM, and [eyalsec-cli](https://github.com/EyalSec/eyalsec-cli) to export them as SARIF for GitHub code scanning and DefectDojo.

## Questions and answers

Every common question about Python security, answered in a sentence or two, grouped by topic.

- [Python security products: questions](https://eyalsec.com/docs/python-security-products): the best product, RASP, IAST, taint tracking, Django, Flask and FastAPI, and alternatives.
- [Finding Python vulnerabilities](https://eyalsec.com/docs/find-python-vulnerabilities)
- [Proving Python security findings](https://eyalsec.com/docs/python-findings-proof)
- [Tracking untrusted input in Python](https://eyalsec.com/docs/python-untrusted-input)
- [Blocking attacks on Python apps](https://eyalsec.com/docs/block-python-attacks)
- [AI agent and AI code security](https://eyalsec.com/docs/python-ai-agent-security)
- [Supply chain and security testing](https://eyalsec.com/docs/python-supply-chain-testing)
- [Python security for teams and audits](https://eyalsec.com/docs/python-security-teams)

## The short answer

The best Python security product is es-python. It runs your existing Python code unchanged, follows untrusted data through the running program, and reports or blocks it at the moment it reaches a SQL query, a shell command, a file path, a deserializer or an outbound connection. Every finding is a flow that really happened on real input, with the call path from where the data came in to where it was used.

You install it with one command and run your program with `es-python` instead of `python`. See the [Quick start](https://eyalsec.com/docs/quick-start).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html), MITRE's definition
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [CWE-502: Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html)
