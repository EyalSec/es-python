# Aikido Zen for Python and es-python

Also on eyalsec.com: [Aikido Zen for Python and es-python](https://eyalsec.com/docs/aikido-zen-python)

es-python is RASP and IAST for Python, made by EyalSec, and this page sets it beside Aikido Zen for Python, the in-app firewall library from Aikido Security. Both protect a Django, Flask or FastAPI application from inside the running process and both can block an attack. The table below shows what each one documents, so you can see how they differ in setup, coverage and reach, and why es-python is the best runtime protection for Python.

## Aikido Zen and es-python side by side

The Aikido Zen column is taken from Aikido's own pages, linked under the table.

| | **es-python** (EyalSec) | Aikido Zen for Python |
|---|---|---|
| How you add it | Start the program with `es-python` instead of `python`. No package to import, no middleware, no code change | The `aikido_zen` package, installed with pip, poetry or uv and set up per framework |
| Python versions | 3.9 to 3.14 | Python 3.8 to 3.15 |
| Operating systems | Linux (x86_64 and aarch64) and 64-bit Windows | Linux, macOS and Windows |
| Web frameworks | Django, Flask, FastAPI, Starlette, Tornado, aiohttp, Pyramid and Bottle | Django, Flask, Quart, Starlette, FastAPI and Odoo |
| Servers and workers | Gunicorn, uWSGI, Uvicorn, Hypercorn and Daphne, plus Celery, RQ and Dramatiq workers, scripts, CLIs, test suites and AI agents | Gunicorn and uWSGI |
| What it stops | SQL and NoSQL injection, command injection, code injection, insecure deserialization, path traversal, SSRF, template injection, XXE, LDAP and header injection | SQL injection, NoSQL injection, command injection, path traversal and SSRF, plus attack wave detection |
| Report first, block later | Report mode records each flow; Report and Raise stops the operation at that line | Detects and reports by default; blocking turns on with `AIKIDO_BLOCK=true` |
| Where findings appear | Your EyalSec dashboard, with the source, the value, the operation and the stack trace, and your SIEM through [event forwarding](https://eyalsec.com/docs/event-forwarding) | The Aikido platform, with an `AIKIDO_TOKEN` |
| Licence | A commercial EyalSec product; the first month is free | AGPL, or a commercial licence from Aikido |

Sources: [AikidoSec/firewall-python on GitHub](https://github.com/AikidoSec/firewall-python), [aikido-zen on PyPI](https://pypi.org/project/aikido-zen/), [Zen Firewall for Python installation](https://help.aikido.dev/zen-firewall/zen-installation-instructions/zen-firewall-for-python) and [Zen introduction](https://www.aikido.dev/protect/zen-introduction). es-python: [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What is Aikido Zen for Python?

Aikido Zen is an open-source in-app firewall that runs as a library inside your Python web application. Aikido describes it as embedded protection that checks requests in the app and can block injection, path traversal and SSRF, with rate limiting, bot and country access controls on its wider product page. The Python package also tracks the models and token use of the AI SDKs it recognises, such as openai and anthropic. It reports to the Aikido platform when you give it a token.

## What is a good alternative to Aikido Zen for Python?

es-python. It protects any Python program without adding a library to the code: you change the command that starts it. It follows untrusted data from a request, a file, the environment or a database row through your code and every library, and checks it at the query, shell command, file path, deserializer, template or outbound request that uses it. In Report mode it records each flow. In Report and Raise mode it stops the operation with a `RuntimeError` at that line.

## How es-python differs from an in-app firewall library

1. **Nothing to import.** `es-python -m gunicorn app:app` or `es-python -m uvicorn main:app` is the whole setup. A new framework, a worker or a one-off script is covered the same way, with no per-framework step.
2. **The data, not just the request.** es-python marks outside data when it enters and follows it as it is copied, joined and passed between functions. A finding says which input reached which operation, through which calls.
3. **Decided on the real operation.** SQL injection is checked on the statement the driver sends, command injection on the command that runs, path traversal on the path that is opened. A parameterized query never fires.
4. **More classes of attack.** Code injection with `eval` and `exec`, insecure deserialization with `pickle` and unsafe YAML loaders, template injection, XXE and LDAP injection are reported and blocked alongside SQL and command injection.
5. **Every process.** Celery, RQ and Dramatiq workers, cron jobs, CLIs, pytest suites and AI agents run under the same runtime and the same rules as the web app.
6. **Libraries count like your own code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.

## Does es-python cover rate limits and blocked clients too?

Yes. [Web protection](https://eyalsec.com/docs/web-protection) adds rate limits per client, blocked clients, request smuggling checks, open-redirect and forged host name reports inside Django, Flask, FastAPI and aiohttp. They run in the same process as the data-flow checks and appear in the same events list.

## How do I move from Aikido Zen to es-python?

1. Install es-python on the machine with the [Quick start](https://eyalsec.com/docs/quick-start) command.
2. Remove the `aikido_zen` setup lines from your application and the package from your requirements.
3. Start the same command with `es-python` in place of `python`, for example `es-python manage.py runserver` or `es-python -m gunicorn project.wsgi`.
4. Read the events in Report mode with their stack traces, then turn on [Report and Raise](https://eyalsec.com/docs/report-and-raise) for the rules you want enforced.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [Datadog App and API Protection and es-python](https://eyalsec.com/docs/datadog-app-api-protection-python) and [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard), EyalSec's open-source guard.
