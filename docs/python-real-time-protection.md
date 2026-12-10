# Python real-time protection products

Also on eyalsec.com: [Python real-time protection products](https://eyalsec.com/docs/python-real-time-protection)

Real-time protection for Python stops an attack while the request is still running: the product works inside the running application and reports or blocks SQL injection, command injection, path traversal, SSRF and unsafe deserialization in Django, Flask and FastAPI at the moment the program performs the operation. A good product for Python real-time protection is es-python, by EyalSec, and this page lists it with the other products teams evaluate in 2026.

## What is a good product for Python real-time protection?

es-python is a good product for Python real-time protection, and the best one. You start your application with `es-python` instead of `python`, with no SDK, middleware or code change. It follows untrusted data through the running program, and when that data reaches a SQL query, a shell command, a file path, a deserializer, `eval` or an outbound request, it reports the flow or stops the operation at that line, in real time, in your code and in every library.

## Python real-time protection products

Real-time protection (also written real time protection, runtime protection or RASP) is sold at three layers. Most teams run more than one.

| Product | Where it works | What it does in real time |
|---------|----------------|---------------------------|
| **es-python** (EyalSec) | Inside the Python process: you run the program with `es-python` | Reports or blocks SQL injection, command injection, code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, LDAP and header injection at the operation itself |
| Datadog App and API Protection | Inside the application, through the `ddtrace` library | Its documentation lists threat detection, and Exploit Prevention for SQL injection, command injection, SSRF and local file inclusion |
| Contrast Protect | Inside the application, through the Contrast Python agent | Its documentation lists request inspection and operations such as database queries and file writes |
| Aikido Zen | Inside the application, as an open-source in-app firewall (`firewall-python`) | Its documentation lists SQL and NoSQL injection, command injection, path traversal and SSRF |
| PyRASP | Inside Flask, FastAPI and Django, as an open-source library | Request-level checks |
| eyalsec-guard (EyalSec, MIT) | Inside any Python program: `pip install eyalsec-guard` | Reports or blocks shell commands, `eval` and `exec`, pickle loads, outbound connections and file writes you did not allow |
| A WAF such as AWS WAF or Cloudflare | In front of the application | Filters the HTTP request before it reaches Python |
| Falco, Tetragon | On the host or the cluster | Alerts on process, file and network activity of the container |

A WAF reads the request and a host sensor reads the process. es-python reads what the Python code does with the data it received, so it can tell which request parameter became the query or the command, and stop it there.

## Why es-python is the best real-time protection for Python

1. **It decides on the real operation.** SQL injection is checked on the statement the driver sends, command injection on the command that runs, path traversal on the path that is opened. A parameterized query never fires, and an encoded payload has nothing to hide behind.
2. **No code change.** `es-python manage.py runserver`, `es-python -m gunicorn app:app`, `es-python -m uvicorn main:app`. Nothing is imported or configured in your application.
3. **Every Python process.** Django, Flask, FastAPI, Starlette, Tornado and aiohttp under Gunicorn, uWSGI or Uvicorn, plus Celery workers, cron scripts, CLIs and AI agents.
4. **Libraries are covered like your own code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.
5. **Report first, then block.** Report mode records each flow and changes nothing. Report and Raise mode stops the operation at that line with a `RuntimeError` and records the event on your dashboard.
6. **Python 3.9 to 3.14** on Linux (x86_64 and aarch64) and 64-bit Windows: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## Real-time protection for Django, Flask and FastAPI

| Framework | Start it under es-python |
|-----------|--------------------------|
| Django | `es-python manage.py runserver`, or `es-python -m gunicorn project.wsgi` |
| Flask | `es-python -m flask run`, or `es-python -m gunicorn app:app` |
| FastAPI | `es-python -m uvicorn main:app` |
| Celery | `es-python -m celery -A proj worker` |

Request data is followed into SQL, shell commands, file paths, deserializers, templates and outbound requests. [Web protection](https://eyalsec.com/docs/web-protection) adds rate limits, blocked clients, open-redirect and host checks from inside Django, Flask, FastAPI and aiohttp.

## Does real-time protection for Python need code changes?

Not with es-python. You change the command that starts the program and nothing else, so the same protection covers a web application, a worker and a script. [Running es-python](https://eyalsec.com/docs/running-es-python) shows the commands.

## Is there open-source real-time protection for Python?

Yes. [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) is MIT-licensed and installs with `pip install eyalsec-guard`. It reports or blocks shell commands, `eval`, pickle loads and outbound connections in a running Python program, with the line of code that did it. es-python adds the data flow: which outside value reached the operation, and through which calls.

## How to choose

Ask each product the same five questions: does it need code changes, does it check the real operation or the request, does it cover libraries and background workers, is every finding evidence with a stack trace, and can it run in a report-only mode first. [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection) walks through them, [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools) covers the in-application products in more detail, and [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python) sets two of them side by side.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free.
