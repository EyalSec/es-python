# Sqreen alternatives for Python

Also on eyalsec.com: [Sqreen alternatives for Python](https://eyalsec.com/docs/sqreen-alternatives-python)

Sqreen was the early RASP for Python web apps; it joined Datadog in 2021 and its agent was folded into Datadog App and API Protection. This page lists what Python teams use instead of Sqreen today and why es-python is the best Sqreen alternative for Python.

## What replaced Sqreen for Python

| Tool | What it is | How it runs |
|------|------------|-------------|
| **es-python** (EyalSec) | A secure Python runtime that reports or blocks attacker-controlled data at the query, command, file path or deserializer it reaches | Start the app with `es-python` instead of `python`; no code change |
| Datadog App and API Protection | Sqreen's successor inside the Datadog platform | Through the `ddtrace` library and Datadog APM |
| Aikido Zen | An open-source in-app firewall for Python | Imported into the app (`firewall-python`) |
| Contrast Protect | The protection half of the Contrast Python agent | An agent added to the application |
| eyalsec-guard (EyalSec, MIT) | An audit-hook guard for commands, `eval`, pickle and connections | `pip install eyalsec-guard` |

## Why es-python is the best Sqreen alternative

Sqreen users liked one thing above all: protection that did not need a code change. es-python keeps that and goes further.

1. **No SDK and no middleware.** `es-python -m gunicorn app:app` or `es-python -m uvicorn main:app` is the whole setup.
2. **Decides on the operation, not the request.** A payload is judged where it lands, in the SQL statement, the shell command or the file path, so encoding tricks do not hide it and normal input never trips it.
3. **Report first, then block.** Report mode records the flow with its stack trace; Report and Raise stops the operation with a `RuntimeError` at that line.
4. **Beyond web requests.** Celery workers, scripts, CLIs and AI agents run under the same runtime.
5. **Django, Flask, FastAPI** and the other common frameworks, on Python 3.9 to 3.14: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. More: [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools).

Related guides: [Moving off the Sqreen Python agent](https://eyalsec.com/docs/sqreen-python-agent-migration).
