# Datadog IAST for Python and es-python

Also on eyalsec.com: [Datadog IAST for Python and es-python](https://eyalsec.com/docs/datadog-iast-python)

es-python is RASP and IAST for Python, made by EyalSec, and this page compares its IAST with Datadog Code Security's Runtime Code Analysis (IAST) for Python. Both watch a running application, follow input from the request to the place it is used, and report a vulnerability only when the input really gets there. The table shows what each one documents for Python, and the sections after it cover how you run each one and why es-python is the best IAST for Python.

## Datadog IAST and es-python side by side

The Datadog column is taken from Datadog's own documentation, linked under the table.

| | **es-python** (EyalSec) | Datadog Code Security, Runtime Code Analysis (IAST) |
|---|---|---|
| How you turn it on | Run the tests or start the app with `es-python` instead of `python` | Set `DD_IAST_ENABLED=true` and start the app through the Datadog SDK, for example `ddtrace-run python app.py`, with Datadog Agent 7.41.1 or later |
| Python versions | 3.9 to 3.14 | Python 3.9 and later on the current `ddtrace` line |
| Web frameworks listed | Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle, plus workers, scripts, test suites and AI agents | Django, Flask and FastAPI |
| Where data is followed from | Network input, files, standard input, environment variables, command-line arguments, database rows and files other users can change | Request URLs, bodies and headers |
| Vulnerability classes | SQL, NoSQL, command and code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, XPath, LDAP and header injection, plus weak crypto and hardcoded credentials | A cross-language list that includes SQL, command and code injection, SSRF, path traversal, XSS, LDAP and header injection, untrusted deserialization and insecure cookies; NoSQL injection is listed for .NET and Node.js |
| Status for Python | Python 3.9 to 3.14 on Linux and 64-bit Windows | Its Python setup page marks code-level vulnerability detection for Python as Preview |
| Same tool blocks in production | Yes: Report and Raise mode stops the operation at that line | Blocking is the separate App and API Protection product |
| Where findings appear | Your EyalSec dashboard and, through [event forwarding](https://eyalsec.com/docs/event-forwarding), your SIEM | The Datadog Vulnerabilities Explorer |

Sources: [Datadog Runtime Code Analysis (IAST)](https://docs.datadoghq.com/security/code_security/iast/), [Enabling Code Security for Python](https://docs.datadoghq.com/security/code_security/iast/setup/python/) and [Python compatibility requirements](https://docs.datadoghq.com/security/code_security/iast/setup/compatibility/python/). es-python: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What is Datadog IAST for Python?

It is the IAST part of Datadog Code Security. The Datadog Python library tags input that arrives in a request, follows it as the code transforms and combines it, and reports a finding when that input reaches an unsafe use such as a SQL query. Findings sit in a vulnerability view inside Datadog, kept apart from static analysis and dependency findings, and Datadog adjusts their severity with runtime context such as whether the service runs in production.

## How is es-python's IAST different?

es-python follows the same idea, untrusted data reaching a dangerous operation, across the whole Python process, and needs no tracing library.

1. **It runs anything Python runs.** A pytest suite, a Django server under a DAST scan, a Celery worker or a script: the same `es-python` command covers each one.
2. **More places data comes from.** Besides network input, you can switch on files, standard input, environment variables, command-line arguments, database rows and files other users can change, each as its own [source](https://eyalsec.com/docs/taint-sources).
3. **Every library on the path.** Data is followed through Django, SQLAlchemy, the database drivers and your own code alike. The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
4. **The real operation.** SQL injection is decided on the statement the driver sends, so a parameterized query never fires.
5. **Each finding is proof.** The event carries the source, the value, the operation it reached and the full call path.
6. **One product for test and production.** The same runtime that reports a flow in CI stops it in production when you turn on [Report and Raise](https://eyalsec.com/docs/report-and-raise).

## How do I run IAST on a Python test suite?

Run the suite under es-python: `es-python -m pytest`. Every test that drives outside data into a dangerous operation becomes an event with the line that did it. In GitHub Actions, [es-python-action](https://github.com/EyalSec/es-python-action) fails the job at the severity you choose; see [CI](https://eyalsec.com/docs/ci).

## Can I use es-python if my team already runs Datadog?

Yes. Datadog stays where your traces, logs and dashboards live. es-python runs the application, and [event forwarding](https://eyalsec.com/docs/event-forwarding) has a recipe that sends each es-python event to the Datadog logs intake, so the findings sit next to the rest of your Datadog data. Start one service with `es-python` in Report mode and read both side by side.

## Which Python frameworks does es-python's IAST cover?

Every one, because you change the start command rather than add an integration:

| You run | Under es-python |
|---------|-----------------|
| Django | `es-python manage.py runserver` |
| Flask | `es-python -m flask run` |
| FastAPI | `es-python -m uvicorn main:app` |
| Celery | `es-python -m celery -A proj worker` |
| Tests | `es-python -m pytest` |

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python IAST tools compared](https://eyalsec.com/docs/python-iast-tools), [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python) and [Python taint analysis tools](https://eyalsec.com/docs/python-taint-analysis-tools).
