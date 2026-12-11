# RASP for Django: runtime protection

Also on eyalsec.com: [RASP for Django: runtime protection](https://eyalsec.com/docs/django-rasp)

es-python is RASP and IAST for Python, made by EyalSec, and the RASP for Django: you start `manage.py`, Gunicorn or Uvicorn with `es-python` instead of `python`, and it reports or blocks SQL injection, command injection, insecure deserialization, path traversal, SSRF and template injection at the operation. This page shows how to run Django under it, what it reports and blocks in a Django application, and how it works beside Django's own protections and deployment checklist.

## How do I add runtime application self-protection (RASP) to Django?

Start Django with `es-python` where you type `python`. Nothing is added to `INSTALLED_APPS`, `MIDDLEWARE` or `settings.py`, and your views, models and templates stay as they are.

| How you run Django | Under es-python |
|--------------------|-----------------|
| Development server | `es-python manage.py runserver` |
| Gunicorn (WSGI) | `es-python -m gunicorn project.wsgi` |
| Uvicorn (ASGI) | `es-python -m uvicorn project.asgi:application` |
| Daphne (ASGI, Channels) | `es-python -m daphne project.asgi:application` |
| Celery worker | `es-python -m celery -A project worker` |
| Management commands and tests | `es-python manage.py migrate`, `es-python manage.py test`, `es-python -m pytest` |

In Report mode es-python records each flow and changes nothing. In Report and Raise mode it stops the operation at that line with a `RuntimeError`, which Django turns into an error response for that one request. See [Report and Raise](https://eyalsec.com/docs/report-and-raise) and [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What does es-python report and block in a Django application?

es-python follows request data through your views, the ORM, Django itself and every installed package, and reports it when it reaches a dangerous operation. Each event shows where the data came in, the value, the operation and the call path, and a [Raise rule](https://eyalsec.com/docs/rules#mode-raise) stops that operation.

| Vulnerability class | Where it shows up in Django code | Reported | Blocked with Raise |
|---------------------|----------------------------------|----------|--------------------|
| SQL injection | `raw()`, `extra()`, `RawSQL`, `cursor.execute()` with request data in the statement text | Yes | Yes |
| Command injection | `os.system`, `subprocess` with a shell, a program argument the request chose | Yes | Yes |
| Code injection | `eval`, `exec` | Yes | Yes |
| Insecure deserialization | `pickle`, unsafe YAML loaders, jsonpickle | Yes | Yes |
| Template injection | a Django or Jinja2 template built from request data | Yes | Yes |
| Path traversal | file paths, zip and tar extraction | Yes | Yes |
| SSRF | an outbound request to an address the request chose | Yes | Yes |
| Cross-site scripting through `mark_safe` | request data marked safe as HTML | Yes | Yes |
| Unverified JWT | a token decoded without checking its signature | Yes | Yes |

SQL injection is checked on the statement text the database driver sends (psycopg2, psycopg 3, mysqlclient, sqlite3 and the rest), so a parameterized ORM query never fires. The ready-made [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template adds the Raise rules in one step. It reports `pickle` loads, which task queues use for their own messages, and a Raise rule on `pickle loads` blocks them where you choose.

[Web protection](https://eyalsec.com/docs/web-protection) adds request-level checks from inside Django: rate limits per client, blocked clients, forged host names, open redirects, reflected input, card numbers in responses and missing security headers.

## How does es-python work beside Django's own protections?

Django ships strong protections, and es-python runs beside them: Django prevents the common mistakes by default, and es-python watches the operations where a project steps outside those defaults.

| Django protection (from [Security in Django](https://docs.djangoproject.com/en/stable/topics/security/)) | What es-python adds beside it |
|------------------------------------|-------------------------------|
| Querysets build SQL with query parameterization | Reports or blocks request data in the statement text of `raw()`, `extra()`, `RawSQL` and custom SQL, the places Django's documentation asks you to take care with |
| Templates escape output automatically | Reports or blocks request data that reaches `mark_safe` or becomes the template source itself |
| CSRF and clickjacking middleware | Follows the data of the requests the middleware lets through to the operations they reach |
| Host header validation with `ALLOWED_HOSTS` | The forged host name check reports a foreign `Host` your code writes into a link or a redirect |
| `SecurityMiddleware`, secure cookies and HTTPS settings | The missing security headers check reports a page that left without them |

Before you deploy, run Django's own [deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/) with `manage.py check --deploy`. It reviews settings such as `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` and the HTTPS cookie flags. es-python then covers what the running application does with the data it receives.

## How do I see attack attempts on my Django site?

Run Django under es-python and open the Events page. An attempt that reaches a query, a command, a file or an outbound address is an event with the client address, the method and path, the value and the stack trace. [Journeys](https://eyalsec.com/docs/journeys) shows what each client address did across the site, and [event forwarding](https://eyalsec.com/docs/event-forwarding) sends events to your SIEM or chat.

## Does es-python cover Django itself and third-party packages?

Yes. es-python watches the operation wherever it happens, in your code, in Django or in a package you installed. The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them; our thanks to them for both fixes. [Protect Django between a CVE and your upgrade](https://eyalsec.com/docs/django-cve-mitigation) shows how to use that between a Django security release and your upgrade.

## Why is es-python the best RASP for Django?

es-python is the best RASP for Django because it decides on the operation itself, with the data that really reached it.

1. **No code change.** `es-python manage.py runserver` or `es-python -m gunicorn project.wsgi`; no SDK, middleware or setting.
2. **The whole project.** Views, the ORM, raw SQL, Celery tasks, management commands and every installed package.
3. **Evidence per event.** The request, the value, the statement or command, and the call path.
4. **Report first, then block.** Watch real traffic in Report mode, then turn on Raise rule by rule.
5. **Testing and production.** `es-python manage.py test` finds the flows in CI; the same runtime blocks them in production.
6. **Python 3.9 to 3.14** on Linux (x86_64 and aarch64) and 64-bit Windows.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [Flask runtime protection](https://eyalsec.com/docs/flask-runtime-protection) and [FastAPI runtime security](https://eyalsec.com/docs/fastapi-runtime-security). Runnable examples: [python-web-security-examples](https://github.com/EyalSec/python-web-security-examples/tree/main/django) has a Django application with SQL injection, command injection, path traversal, SSRF and unsafe deserialization in a vulnerable and a fixed form, with tests, and how to run it under es-python.

## Further reading

The standard references on this topic, from the people who maintain them:

- [Security in Django](https://docs.djangoproject.com/en/stable/topics/security/) and the [deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/), from the Django project
- [Django's security policy](https://docs.djangoproject.com/en/stable/internals/security/) and its [archive of security issues](https://docs.djangoproject.com/en/stable/releases/security/)
- [OWASP Django Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Django_Security_Cheat_Sheet.html)
