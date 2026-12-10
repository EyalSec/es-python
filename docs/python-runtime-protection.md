# Runtime protection for Python

Also on eyalsec.com: [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection)

Runtime application self-protection (RASP), interactive application security testing (IAST), application detection and response (ADR) and runtime security all describe one idea: real-time protection that works from inside the running application. This page explains what each term means for Python, what to look for, and why es-python is the best runtime protection for Python.

## What the terms mean

The names come from different vendors and analysts, but they describe overlapping jobs.

- **RASP** watches a running application and blocks attacks inside it.
- **IAST** watches an application while tests or a scanner exercise it and reports the vulnerabilities those runs reach.
- **ADR** (application detection and response) reports attacks on a production application so a team can respond.
- **Runtime security**, or **real-time protection**, is the general term for all of the above. [Python real-time protection products](https://eyalsec.com/docs/python-real-time-protection) lists the products.

es-python does all four jobs with one runtime. In Report mode it is IAST and ADR: it records every flow of untrusted data into a dangerous operation, in tests or in production. In Report and Raise mode it is RASP: it stops that operation.

## What to look for in Python runtime protection

These are the questions worth asking of any product in this category.

1. **Does it need code changes?** es-python needs none. You run `es-python app.py` instead of `python app.py`, or start your server the same way, for example `es-python -m flask run` or `es-python -m gunicorn app:app`.
2. **Does it see the real operation, or a guess from the request?** es-python checks the query, command or path your program actually uses, so encoding tricks that change how input looks do not change what it sees.
3. **Does it cover libraries as well as your code?** es-python watches the operation wherever it happens, in Django, SQLAlchemy, subprocess or your own code alike. That is how it surfaced the flows behind two SQL injection flaws in Django itself, CVE-2024-42005 and CVE-2025-57833, which Django's security team fixed.
4. **Is each finding evidence?** Every es-python event is a flow that really happened on real input, with the source, the value, the operation and the stack trace.
5. **Can you start safely?** Report mode never changes what your program does. You block only after you have watched.

## Frameworks and platforms

es-python runs any Python program, so it protects Django, Flask, FastAPI, Starlette, aiohttp, Tornado, Pyramid, Sanic, Celery workers, scripts and AI agents the same way. Its [web protection](https://eyalsec.com/docs/web-protection) checks (rate limits, blocked clients, open redirects, forged host names, missing security headers) run in Django, Flask, FastAPI and other Starlette applications, and aiohttp. It runs on glibc-based Linux and on Windows, for Python 3.9 to 3.14, on servers, in [containers](https://eyalsec.com/docs/containers) and in [CI](https://eyalsec.com/docs/ci).

## Getting started

Add a machine on the dashboard, run the install command, and start your application under es-python. See the [Quick start](https://eyalsec.com/docs/quick-start) and [How EyalSec works](https://eyalsec.com/docs/how-it-works).

## Further reading

The standard references on this topic, from the people who maintain them:

- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/)
- [Python security considerations](https://docs.python.org/3/library/security_warnings.html), the standard library modules the Python docs flag
