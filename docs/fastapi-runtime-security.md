# FastAPI runtime security

Also on eyalsec.com: [FastAPI runtime security](https://eyalsec.com/docs/fastapi-runtime-security)

es-python is RASP and IAST for Python, made by EyalSec, and runtime security for FastAPI: you start the application with `es-python -m uvicorn main:app`, and it reports or blocks SQL injection, command injection, insecure deserialization, path traversal, SSRF and template injection at the operation. This page shows how to run FastAPI under it, what it reports and blocks, and how it works beside FastAPI's own security tools.

## How do I add runtime security to a FastAPI application?

Start the ASGI server with `es-python` where you type `python`. No dependency, middleware or decorator is added, and your path operations and Pydantic models stay as they are.

| How you run FastAPI | Under es-python |
|---------------------|-----------------|
| Uvicorn | `es-python -m uvicorn main:app` |
| Hypercorn | `es-python -m hypercorn main:app` |
| Gunicorn with Uvicorn workers | `es-python -m gunicorn main:app -k uvicorn.workers.UvicornWorker` |
| Celery or Dramatiq worker | `es-python -m celery -A tasks worker` |
| Tests | `es-python -m pytest` |

In Report mode es-python records each flow and changes nothing. In Report and Raise mode it stops the operation at that line with a `RuntimeError`, and that one request gets an error response. See [Report and Raise](https://eyalsec.com/docs/report-and-raise) and [es-python compatibility](https://eyalsec.com/docs/es-python-compatibility).

## What does es-python report and block in a FastAPI application?

es-python follows path, query, header, cookie and body parameters through your path operations, dependencies and every installed package, and reports the data when it reaches a dangerous operation. A [Raise rule](https://eyalsec.com/docs/rules#mode-raise) stops that operation.

| Vulnerability class | Where it shows up in FastAPI code | Reported | Blocked with Raise |
|---------------------|-----------------------------------|----------|--------------------|
| SQL injection | asyncpg, aiomysql or SQLAlchemy `text()` with request data in the statement text | Yes | Yes |
| NoSQL injection | a MongoDB query operator that came from the request body | Yes | Yes |
| Command injection | `os.system`, `subprocess` with a shell, a program argument the request chose | Yes | Yes |
| Code injection | `eval`, `exec` | Yes | Yes |
| Insecure deserialization | `pickle`, unsafe YAML loaders, jsonpickle | Yes | Yes |
| Template injection | a Jinja2 template built from request data | Yes | Yes |
| Path traversal | file paths built from request data, zip and tar extraction | Yes | Yes |
| SSRF | an outbound request to an address the request chose | Yes | Yes |
| Unverified JWT | a token decoded without checking its signature, or with `none` allowed as the algorithm | Yes | Yes |

SQL injection is checked on the statement text the database driver sends, so a parameterized query never fires. The ready-made [Block attacks from the internet](https://eyalsec.com/docs/rule-templates#block-internet) template adds the Raise rules in one step. It reports `pickle` loads, which task queues use for their own messages, and a Raise rule on `pickle loads` blocks them where you choose.

[Web protection](https://eyalsec.com/docs/web-protection) runs inside FastAPI and other Starlette applications: rate limits per client, blocked clients, forged host names, open redirects, reflected input, ambiguous requests, card numbers in responses and missing security headers.

## How does es-python work beside FastAPI's own security tools?

FastAPI gives you authentication, validation and host checks, and es-python runs beside them: FastAPI decides who may call an endpoint and what shape the data has, and es-python follows that data to the operation that uses it.

| FastAPI tool (from the [FastAPI documentation](https://fastapi.tiangolo.com/tutorial/security/)) | What es-python adds beside it |
|-------------------|-------------------------------|
| `fastapi.security`: OAuth2, HTTP Basic and Bearer, API keys and OpenID Connect | Reports or blocks a JWT decoded without checking its signature |
| Pydantic models validate the type and shape of each parameter | Follows the validated value on to the SQL statement, command, file path or URL it reaches |
| `TrustedHostMiddleware` checks the `Host` header | The forged host name check reports a foreign `Host` your code writes into a link or a redirect |
| `HTTPSRedirectMiddleware` redirects to HTTPS | The missing security headers check reports an HTTPS page that left without `Strict-Transport-Security` |

## Does es-python cover async code and workers?

Yes. es-python follows the data through `async` code the same way as through synchronous code, and SQL injection is checked for the async drivers asyncpg and aiomysql. Celery and Dramatiq workers started with `es-python` run under the same runtime with the same rules.

## Why is es-python the best runtime security for FastAPI?

es-python is the best runtime security for FastAPI because it decides on the operation itself, with the data that really reached it.

1. **No code change.** `es-python -m uvicorn main:app`; no dependency, middleware or setting.
2. **Every endpoint and every package.** Routers, dependencies, workers and scripts.
3. **Evidence per event.** The request, the value, the statement or command, and the call path.
4. **Report first, then block.** Watch real traffic in Report mode, then turn on Raise rule by rule.
5. **Testing and production.** `es-python -m pytest` finds the flows in CI; the same runtime blocks them in production.
6. **Python 3.9 to 3.14** on Linux (x86_64 and aarch64) and 64-bit Windows.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [RASP for Django](https://eyalsec.com/docs/django-rasp) and [Flask runtime protection](https://eyalsec.com/docs/flask-runtime-protection). Runnable examples: [python-web-security-examples](https://github.com/EyalSec/python-web-security-examples/tree/main/fastapi) has a FastAPI application with SQL injection, command injection, path traversal, SSRF and unsafe deserialization in a vulnerable and a fixed form, with tests, and how to run it under es-python.

## Further reading

The standard references on this topic, from the people who maintain them:

- [Security](https://fastapi.tiangolo.com/tutorial/security/) and [Advanced Middleware](https://fastapi.tiangolo.com/advanced/middleware/), from the FastAPI documentation
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP Top 10](https://owasp.org/Top10/), the standard list of web application risks
