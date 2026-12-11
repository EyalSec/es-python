# Flask runtime protection

Also on eyalsec.com: [Flask runtime protection](https://eyalsec.com/docs/flask-runtime-protection)

es-python is RASP and IAST for Python, made by EyalSec, and runtime protection for Flask: you start the application with `es-python -m flask run` or `es-python -m gunicorn app:app`, and it reports or blocks SQL injection, command injection, insecure deserialization, path traversal, SSRF and template injection at the operation. This page shows how to run Flask under it, what it reports and blocks, and how it works beside Flask's own security guidance.

## How do I add runtime protection to a Flask application?

Start Flask with `es-python` where you type `python`. No extension is registered and no line of the application changes.

| How you run Flask | Under es-python |
|-------------------|-----------------|
| Development server | `es-python -m flask run` |
| Gunicorn | `es-python -m gunicorn app:app` |
| A script that calls `app.run()` | `es-python app.py` |
| Celery or RQ worker | `es-python -m celery -A tasks worker` |
| Tests | `es-python -m pytest` |

In Report mode es-python records each flow and changes nothing. In Report and Raise mode it stops the operation at that line with a `RuntimeError`, which Flask answers as an error for that one request. See [Report and Raise](https://eyalsec.com/docs/report-and-raise) and [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What does es-python report and block in a Flask application?

es-python follows `request.args`, `request.form`, JSON bodies, headers, cookies and uploaded files through your view functions and every installed package, and reports the data when it reaches a dangerous operation. A [Raise rule](https://eyalsec.com/docs/rules#mode-raise) stops that operation.

| Vulnerability class | Where it shows up in Flask code | Reported | Blocked with Raise |
|---------------------|---------------------------------|----------|--------------------|
| SQL injection | `cursor.execute()` or SQLAlchemy `text()` with request data in the statement text | Yes | Yes |
| Command injection | `os.system`, `subprocess` with a shell, a program argument the request chose | Yes | Yes |
| Code injection | `eval`, `exec` | Yes | Yes |
| Insecure deserialization | `pickle`, unsafe YAML loaders, jsonpickle | Yes | Yes |
| Template injection | `render_template_string` with request data in the template source | Yes | Yes |
| Path traversal | file paths built from request data, zip and tar extraction | Yes | Yes |
| SSRF | an outbound request to an address the request chose | Yes | Yes |
| Cross-site scripting through `Markup` | request data marked safe as HTML | Yes | Yes |
| Unverified JWT | a token decoded without checking its signature | Yes | Yes |

SQL injection is checked on the statement text the database driver sends, so a parameterized query never fires. The ready-made [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template adds the Raise rules in one step. It reports `pickle` loads, which task queues use for their own messages, and a Raise rule on `pickle loads` blocks them where you choose. The [live demo](https://vp.eyalsec.com) is a Flask application you can attack to see what is recorded and blocked.

[Web protection](https://eyalsec.com/docs/web-protection) adds request-level checks from inside Flask: rate limits per client, blocked clients, forged host names, open redirects, reflected input, card numbers in responses and missing security headers.

## How does es-python work beside Flask's security guidance?

Flask's documentation lists what Flask does by default and what the application takes care of, and es-python runs beside both.

| Flask guidance (from [Security Considerations](https://flask.palletsprojects.com/en/stable/web-security/)) | What es-python adds beside it |
|-----------------------------|-------------------------------|
| Jinja escapes values automatically, and asks for care when calling `Markup` on user data | Reports or blocks request data that reaches `Markup` or becomes template source |
| Security headers such as HSTS, CSP, `X-Content-Type-Options` and `X-Frame-Options`, which Flask-Talisman can manage | The missing security headers check reports a page that left without them, and can add the safe ones |
| `TRUSTED_HOSTS` restricts the `Host` header | The forged host name check reports a foreign `Host` your code writes into a link or a redirect |
| `MAX_CONTENT_LENGTH` and the form limits bound resource use | Rate limits per client, and Raise rules for compression bombs and catastrophic regular expressions |

Flask leaves the database layer to you, so the SQL your views build is exactly where es-python looks: at the statement the driver sends, whichever library built it.

## Does es-python cover Flask extensions and background workers?

Yes. es-python watches the operation wherever it happens, so Flask extensions, SQLAlchemy and any other installed package are covered like your own code. Celery and RQ workers started with `es-python` run under the same runtime with the same rules.

## Why is es-python the best runtime protection for Flask?

es-python is the best runtime protection for Flask because it decides on the operation itself, with the data that really reached it.

1. **No code change.** `es-python -m flask run` or `es-python -m gunicorn app:app`; no extension, decorator or setting.
2. **Every route and every package.** Blueprints, extensions, workers and scripts.
3. **Evidence per event.** The request, the value, the statement or command, and the call path.
4. **Report first, then block.** Watch real traffic in Report mode, then turn on Raise rule by rule.
5. **Testing and production.** `es-python -m pytest` finds the flows in CI; the same runtime blocks them in production.
6. **Python 3.9 to 3.14** on Linux (x86_64 and aarch64) and 64-bit Windows.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [RASP for Django](https://eyalsec.com/docs/django-rasp) and [FastAPI runtime security](https://eyalsec.com/docs/fastapi-runtime-security). Runnable examples: [python-web-security-examples](https://github.com/EyalSec/python-web-security-examples/tree/main/flask) has a Flask application with SQL injection, command injection, path traversal, SSRF and unsafe deserialization in a vulnerable and a fixed form, with tests, and how to run it under es-python.

## Further reading

The standard references on this topic, from the people who maintain them:

- [Security Considerations](https://flask.palletsprojects.com/en/stable/web-security/) and [Deploying to Production](https://flask.palletsprojects.com/en/stable/deploying/), from the Flask documentation
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html), MITRE's definition
