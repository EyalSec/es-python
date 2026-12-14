# PyRASP and es-python compared for Python

Also on eyalsec.com: [PyRASP and es-python compared for Python](https://eyalsec.com/docs/pyrasp-python)

es-python is RASP and IAST for Python, made by EyalSec, and this page compares it with PyRASP, an open-source runtime application self-protection package for Python web servers. Both aim to stop attacks from inside the application rather than at the network edge. They take different routes to that goal, and the table and sections below set out what each documents so you can see which approach fits the programs you run, and why es-python is the best runtime protection for Python.

## PyRASP and es-python side by side

The PyRASP column is taken from its PyPI page and the repository it links to, listed under the table.

| | **es-python** (EyalSec) | PyRASP |
|---|---|---|
| What it is | A Python runtime: start the program with `es-python` instead of `python`, with no package to add and no code change | A package added to the application, from ParaCyberBellum |
| What it covers | Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle apps, Celery, RQ and Dramatiq workers, scripts, CLIs, test suites and AI agents | Flask, FastAPI, aiohttp and Django web servers, ASGI and WSGI gateways, serverless functions on Azure and Google Cloud, and MCP servers |
| Python versions | 3.9 to 3.14 | Python 3.10 and later; the package lists 3.10, 3.11 and 3.12 |
| How it detects | Follows outside data into the operation that uses it and decides on that operation | Its description names decoys, thresholds, system and application internals, and machine learning, with no signatures |
| Extra features it lists | Web protection (rate limits, blocked clients, request smuggling, open redirect and host checks), CI gating, event forwarding to a SIEM | Basic telemetry (CPU, memory, request counts), zero-trust application access for browsers, prompt-injection and data-leak checks for MCP tools and LLM front ends |
| Configuration | Per machine on the EyalSec dashboard | A local configuration file, or one fetched from a remote server |
| Licence | A commercial EyalSec product; the first month is free | Creative Commons Attribution-NonCommercial-ShareAlike 4.0 |

Sources: [pyrasp on PyPI](https://pypi.org/project/pyrasp/) (version 0.10.2, October 2026) and its repository, [github.com/rbidou/pyrasp](https://github.com/rbidou/pyrasp). es-python: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What is PyRASP?

PyRASP is a runtime application self-protection package for Python web applications, written by Renaud Bidou of ParaCyberBellum. You add it to a Flask, FastAPI, aiohttp or Django application and it inspects traffic from inside the app. Its description stresses that it does not rely on attack signatures. It can also send logs and telemetry to a remote server and share threat information between instances.

## How does es-python differ from PyRASP?

The main difference is where the decision is made. es-python decides at the operation, with the data that really reached it.

1. **Taint flow to the real operation.** es-python marks data from the network, files, the environment and other [sources](https://eyalsec.com/docs/taint-sources) when it enters, and follows it through every copy, join and function call. When that data reaches a SQL statement, a shell command, a file path, a deserializer, a template or an outbound request, es-python checks the operation itself. A parameterized query never fires, and an encoded payload cannot hide, because the check runs on the final statement.
2. **Report, or Report and Raise.** In Report mode es-python records each flow with the source, the value, the operation and the stack trace, and the program carries on unchanged. In [Report and Raise](https://eyalsec.com/docs/report-and-raise) mode it stops that operation at that line with a `RuntimeError`. You choose per machine and per kind of event, so you can watch first and block rule by rule.
3. **Every process.** Web apps, background workers, scheduled jobs, command-line tools, test suites and AI agents all run under the same runtime with the same rules. There is no per-framework setup, because nothing is added to the code.
4. **Libraries count like your own code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
5. **Findings as evidence.** Each event names where the data came from, the value, the operation and the full call path, so a developer can go straight to the line.

## Which attacks does es-python stop in a Python web app?

SQL injection, NoSQL, Cypher and XPath injection, LDAP injection, command injection, code injection through `eval` and `exec`, insecure deserialization, template injection, path traversal including zip and tar escapes, SSRF to internal addresses, XXE, and cross-site scripting through `mark_safe` or `Markup`. Each one is reported and can be blocked in Django, Flask, FastAPI, scripts and workers alike. The full matrix is on [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility#blocking-matrix).

## Can es-python protect a Python MCP server or AI agent?

Yes. Start the agent or the MCP server with `es-python agent.py`. A model's answer arrives over the network, so es-python treats it like a request. When that text reaches a shell command, `eval`, a file path or an outbound request, es-python reports it with the call path, and Report and Raise stops it. [Securing Python AI agents](https://eyalsec.com/docs/secure-python-ai-agents) covers the setup.

## How do I start?

| Framework | Start it under es-python |
|-----------|--------------------------|
| Django | `es-python manage.py runserver`, or `es-python -m gunicorn project.wsgi` |
| Flask | `es-python -m flask run` |
| FastAPI | `es-python -m uvicorn main:app` |
| aiohttp or a script | `es-python app.py` |

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection) and [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard), EyalSec's open-source guard (MIT).
