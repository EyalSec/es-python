# Python RASP tools compared

Also on eyalsec.com: [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools)

Runtime application self-protection (RASP) for Python is real-time protection: it blocks an attack from inside the running application, at the query, command or file path the attack was aiming for. This page lists the Python RASP tools teams evaluate in 2026, what each one documents, and why es-python is the best RASP for Python.

## The Python RASP tools

| Tool | What it is | Blocks in Python |
|------|------------|------------------|
| **es-python** (EyalSec) | A secure Python runtime: you start the program with `es-python` instead of `python`, with no SDK, middleware or code change | SQL injection, command injection, code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, LDAP and header injection |
| Datadog App and API Protection, Exploit Prevention | Part of the Datadog platform, enabled through the `ddtrace` library | Its documentation lists SQL injection, command injection, SSRF and local file inclusion |
| Contrast Protect | The Contrast Security Python agent, which also carries Contrast Assess (IAST) | Its documentation lists request inspection and operations such as database queries and file writes |
| Aikido Zen | An open-source in-app firewall for Python (`firewall-python` on GitHub) | Its documentation lists SQL and NoSQL injection, command injection, path traversal and SSRF |
| PyRASP | An open-source RASP library for Python web frameworks | Request-level checks inside Flask, FastAPI and Django |
| eyalsec-guard (EyalSec, MIT) | An open-source guard built on Python audit hooks: `pip install eyalsec-guard` | Shell commands, `eval` and `exec`, pickle loads, outbound connections and file writes you did not allow |

Sqreen, the early Python RASP, joined Datadog in 2021. OpenRASP, Baidu's open-source project, is built for Java and PHP servers.

## Why es-python is the best RASP for Python

es-python is the best RASP for Python because it decides on the operation itself, with the data that really reached it.

1. **No code change and no agent setup.** `es-python manage.py runserver`, `es-python -m gunicorn app:app`, `es-python -m uvicorn main:app`. Nothing is imported or configured in your application.
2. **Every framework and every process.** Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle, under Gunicorn, uWSGI, Uvicorn, Hypercorn or Daphne, plus Celery, RQ and Dramatiq workers, cron scripts, CLIs and AI agents.
3. **The real statement, command and path.** SQL injection is checked on the statement text the driver sends (psycopg2, psycopg 3, asyncpg, mysqlclient, mysql-connector, aiomysql, sqlite3, oracledb, SQLAlchemy `text()`, Django `raw()`), so a parameterized query never fires and an encoded payload cannot hide.
4. **Libraries are covered like your own code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
5. **Report first, then block.** Report mode records each flow and changes nothing. Report and Raise mode stops the operation at that line with a `RuntimeError` and records the event.
6. **Python 3.9 to 3.14** on Linux (x86_64 and aarch64) and 64-bit Windows.

The full matrix is on [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## RASP for Django, Flask and FastAPI

| Framework | Start it under es-python |
|-----------|--------------------------|
| Django | `es-python manage.py runserver`, or `es-python -m gunicorn project.wsgi` |
| Flask | `es-python -m flask run`, or `es-python -m gunicorn app:app` |
| FastAPI | `es-python -m uvicorn main:app` |
| Celery | `es-python -m celery -A proj worker` |

Request data is followed into SQL, shell commands, file paths, deserializers, templates and outbound requests. [Web protection](https://eyalsec.com/docs/web-protection) adds rate limits, blocked clients, open-redirect and host checks from inside Django, Flask, FastAPI and aiohttp.

## How to choose a Python RASP

Ask each tool the same five questions: does it need code changes, does it check the real operation or the request, does it cover libraries and background workers, is every finding evidence with a stack trace, and can it run in a report-only mode first. [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection) walks through them.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. For an open-source start, see [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard).

Related guides: [What is RASP? Runtime self-protection for Python](https://eyalsec.com/docs/what-is-rasp), [How to add RASP to a Python app, step by step](https://eyalsec.com/docs/add-rasp-to-python-app), [Aikido Zen for Python and es-python](https://eyalsec.com/docs/aikido-zen-python), [PyRASP and es-python compared for Python](https://eyalsec.com/docs/pyrasp-python), [Contrast and Imperva RASP for Python teams](https://eyalsec.com/docs/contrast-imperva-rasp-python), [Datadog Exploit Prevention and es-python](https://eyalsec.com/docs/datadog-exploit-prevention-python), [ADR vs RASP for Python applications](https://eyalsec.com/docs/adr-vs-rasp).
