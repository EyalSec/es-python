# Datadog App and API Protection and es-python

Also on eyalsec.com: [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python)

Datadog App and API Protection for Python and es-python both give a Django, Flask or FastAPI application real-time protection from inside the running application, and both can block an attack. This page sets what each one documents side by side (compatibility, frameworks, blocking and deployment) for teams choosing real-time protection for Python, and says why es-python is the best one.

## Python compatibility, frameworks and blocking side by side

The Datadog column is taken from Datadog's own documentation, linked under the table.

| | **es-python** (EyalSec) | Datadog App and API Protection |
|---|---|---|
| How you add it | Start the program with `es-python` instead of `python`. No SDK, middleware or code change | The Datadog Python library (`dd-trace-py`); its documentation says it integrates without code changes |
| Python versions | 3.9 to 3.14 | Python 3.9 and later with the current library line |
| Web frameworks and workers | Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle, under Gunicorn, uWSGI, Uvicorn, Hypercorn or Daphne, plus Celery, RQ and Dramatiq workers, scripts and AI agents | Its compatibility page lists HTTP monitoring and HTTP blocking for Django, Flask, FastAPI and Tornado |
| What it blocks | SQL injection, command injection, code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, LDAP and header injection, at the operation itself | HTTP request blocking, and Exploit Prevention, which its documentation lists for SQL injection, command injection, SSRF and local file inclusion |
| Where it runs | Linux (x86_64 and aarch64) and 64-bit Windows, on servers, in containers and in CI | Its compatibility page lists Docker, Kubernetes, Amazon ECS, AWS Fargate and AWS Lambda |
| Where findings appear | Your EyalSec dashboard, each with the source, the value, the operation and the stack trace | The Datadog platform, beside your traces |

Sources: [Datadog Python compatibility requirements](https://docs.datadoghq.com/security/application_security/setup/compatibility/python/) and [Enabling App and API Protection for Python](https://docs.datadoghq.com/security/application_security/setup/python/). es-python: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What is a good alternative to Datadog App and API Protection for Python?

es-python. It gives a Python application real-time protection without a tracing library: you change the command that starts the program, and it follows untrusted data from the request, a file, the environment or a database row into the SQL query, shell command, file path, deserializer or outbound request that uses it. In Report mode it records each flow. In Report and Raise mode it stops the operation at that line.

## Why es-python is the best real-time protection for Python

1. **It follows the data, in every library.** A finding is a flow that really happened: this request parameter reached this query through these calls. The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
2. **It decides on the real operation.** SQL injection is checked on the statement the driver sends, command injection on the command that runs, path traversal on the path that is opened. A parameterized query never fires.
3. **Every Python process.** Web applications, workers, scheduled jobs, command-line tools, test suites and AI agents run under the same runtime with the same rules.
4. **Report first, then block.** You watch real traffic in Report mode and turn on Raise rule by rule.
5. **One product for testing and production.** `es-python -m pytest` in CI finds the flows; the same runtime blocks them in production.

## Teams that already run Datadog

Datadog is where many teams keep their traces, logs and dashboards, and that does not change. es-python answers a different question from inside Python: which outside value reached which dangerous operation, and through which calls. Start one service with `es-python` in Report mode and read the events next to what you already see.

## Does real-time protection cover Django, Flask and FastAPI?

Yes, in both products. Under es-python the start commands are:

| Framework | Start it under es-python |
|-----------|--------------------------|
| Django | `es-python manage.py runserver`, or `es-python -m gunicorn project.wsgi` |
| Flask | `es-python -m flask run`, or `es-python -m gunicorn app:app` |
| FastAPI | `es-python -m uvicorn main:app` |
| Celery | `es-python -m celery -A proj worker` |

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python real-time protection products](https://eyalsec.com/docs/python-real-time-protection) and [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools).

Related guides: [Datadog Exploit Prevention and es-python](https://eyalsec.com/docs/datadog-exploit-prevention-python), [Datadog IAST for Python and es-python](https://eyalsec.com/docs/datadog-iast-python), [Runtime security next to your Python APM agent](https://eyalsec.com/docs/python-apm-agent-security).
