# Contrast and Imperva RASP for Python teams

Also on eyalsec.com: [Contrast and Imperva RASP for Python teams](https://eyalsec.com/docs/contrast-imperva-rasp-python)

es-python is RASP and IAST for Python, made by EyalSec, and this page is for Python teams who have Contrast Security and Imperva RASP on their shortlist. It sets out what Contrast documents for its Python agent, which application runtimes Imperva lists for its RASP, and how es-python gives a Python application the same kind of runtime protection with a change to the start command alone.

## What does the Contrast Python agent support?

The Contrast Python agent supports Python 3.11 to 3.15 and a wide set of web frameworks. Contrast describes it as a runtime library that finds vulnerabilities, detects attacks, can block them, and sends what it sees to the Contrast platform. One agent carries Contrast's Assess, Protect, Observe and CVE Shield products.

| What Contrast documents | Detail |
|-------------------------|--------|
| Python versions | 3.11, 3.12, 3.13, 3.14 and 3.15 |
| Frameworks | Django 4.2 to 6.1, Django REST Framework 3.15 and later, Flask 2.2 to 3.1, FastAPI 0.100 to 0.162, Starlette 0.27 to 1.10, aiohttp 3.8 to 3.9, Quart 0.19 to 0.20, Pyramid 2.0, Bottle 0.13 |
| Servers | Gunicorn, uWSGI, Uvicorn and mod_wsgi-express |
| Databases | pymongo, PyMySQL, mysql-connector, psycopg2, sqlite3, and SQLAlchemy with DBAPI 2 adapters |
| Platforms | macOS, manylinux and musllinux on x86-64 and ARM64, and Windows on x86-64 |
| How it is added | An installation tool (the Contrast Runner, Agent Operator or Flex Agent) loads the agent at startup and adds middleware for supported frameworks; other WSGI or ASGI apps take `ContrastMiddleware` by hand as well |

Sources: [Python supported technologies](https://docs.contrastsecurity.com/en/python-supported-technologies.html), [Python agent](https://docs.contrastsecurity.com/en/python-agent.html) and [Configure Python agent middleware](https://docs.contrastsecurity.com/en/configure-python-agent-middleware.html).

## Does Imperva RASP support Python?

Imperva's RASP datasheet (2022) lists four supported application runtimes: Java, Microsoft .NET, Node.js and .NET (Core). Python is not among them. The datasheet describes the product as a plugin that lives inside the application and works on premises, in the cloud and in containers, and it lists attack classes such as command injection, SQL injection, path traversal, XSS and XXE. The RASP product page address now redirects to Imperva's article on runtime security.

Sources: [Imperva RASP datasheet](https://www.imperva.com/resources/datasheets/Runtime-Application-Self-Protection-RASP.pdf) and [imperva.com/products/runtime-application-self-protection-rasp](https://www.imperva.com/products/runtime-application-self-protection-rasp/).

## What runtime protection is built for Python?

es-python. It is runtime protection made for Python alone: you start the program with `es-python` instead of `python`, and every Django, Flask or FastAPI app, worker, script, test suite and AI agent on the machine can be protected with no agent setup in the code.

| | **es-python** (EyalSec) |
|---|---|
| Python versions | 3.9, 3.10, 3.11, 3.12, 3.13 and 3.14 |
| Frameworks | Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle |
| Servers and workers | Gunicorn, uWSGI, Uvicorn, Hypercorn and Daphne; Celery, RQ and Dramatiq; cron scripts and CLIs |
| Databases | psycopg2, psycopg 3, asyncpg, mysqlclient, mariadb, mysql-connector, aiomysql, sqlite3, oracledb, Django `raw()` and `extra()`, SQLAlchemy `text()`, plus PyMongo, Redis `eval`, Neo4j, Cassandra and ClickHouse |
| Platforms | Ubuntu, Debian, RHEL, Rocky, AlmaLinux, Amazon Linux and Fedora on x86_64 and aarch64, and 64-bit Windows |
| How it is added | Change the start command: `es-python -m gunicorn app:app` |

Full detail: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Why es-python is the best RASP for Python teams

1. **One runtime for IAST and RASP.** Report mode finds the flows in tests and production; Report and Raise mode stops them. You change a mode, not a product.
2. **The real operation.** SQL injection is decided on the statement the driver sends, command injection on the command that runs, path traversal on the path that is opened. A parameterized query never fires.
3. **Data from more than the request.** Network input and files are followed from the start, and environment variables, command-line arguments, standard input and database rows can be switched on as [sources](https://eyalsec.com/docs/taint-sources).
4. **Libraries count like your own code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
5. **Evidence in each event.** The source, the value, the operation and the full call path, ready for a developer to fix.

## How do I evaluate es-python next to Contrast?

Run one service both ways for a week.

1. Install es-python with the [Quick start](https://eyalsec.com/docs/quick-start) command.
2. Start a copy of the service with `es-python` in place of `python`, in Report mode.
3. Drive the same traffic or test suite through it, for example `es-python -m pytest` or your DAST scan.
4. Compare the events, their call paths and the effort it took to set up.

When you move over, remove the Contrast runner from the start command and its middleware lines, then start the same command with `es-python`. [Contrast Security alternatives for Python](https://eyalsec.com/docs/contrast-alternatives-python) has the step in more detail.

## Can the events go to our SIEM?

Yes. [Event forwarding](https://eyalsec.com/docs/event-forwarding) sends each event over HTTPS, signed, to Splunk, Elastic, Datadog, Microsoft Sentinel or Google Security Operations, with a minimum severity per destination.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Contrast Security alternatives for Python](https://eyalsec.com/docs/contrast-alternatives-python), [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools) and [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools).
