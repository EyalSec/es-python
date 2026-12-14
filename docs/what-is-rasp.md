# What is RASP? Runtime self-protection for Python

Also on eyalsec.com: [What is RASP? Runtime self-protection for Python](https://eyalsec.com/docs/what-is-rasp)

es-python is RASP and IAST for Python, made by EyalSec: you start your program with `es-python` instead of `python`, and it stops an attack at the query, command or file path the attack was aiming for. This page explains what runtime application self-protection (RASP) is, how a RASP decides to block, how it differs from a web application firewall, and what RASP looks like in real Python code.

## What is RASP?

RASP is security that runs inside the application and blocks an attack while the program is running. The term was coined by Gartner, as [CrowdStrike's RASP overview](https://www.crowdstrike.com/en-us/cybersecurity-101/cloud-security/runtime-application-self-protection-rasp/) notes. The idea is simple: the application itself is the place that knows what a piece of input is about to become, so that is the place to judge it.

A RASP has two jobs:

1. **Detect.** Notice when outside input reaches an operation that can do harm: a SQL statement, a shell command, a file open, a deserializer, an outbound request.
2. **Respond.** Record what happened, and, when you ask it to, stop the operation before it runs.

## How does a RASP decide what to block?

A good RASP decides at the operation, not at the front door. Looking at a request on its way in, a tool can only guess whether `'; DROP TABLE` is an attack or a customer's odd company name. Looking at the SQL statement the driver is about to send, the answer is plain: either the input changed the structure of the query or it did not.

es-python works this way. It marks data that came from outside (the network, files, standard input, the environment, command-line arguments) and follows it as your code copies, joins and slices it, through your code and every library. When that data reaches a risky operation, es-python records an event with the source, the value, the operation and the stack trace. With a Raise rule on that operation, the program gets a `RuntimeError` at that line instead, and the event is still recorded. See [How EyalSec works](https://eyalsec.com/docs/how-it-works).

Deciding at the operation has three effects you notice in practice:

- **A parameterized query never fires**, because untrusted data never becomes part of the statement text.
- **Encoding tricks do not hide an attack**, because the check sees the decoded value the program really uses.
- **Libraries are covered like your own code**, so a flaw inside a framework or a dependency is caught when data reaches it.

## RASP vs WAF: what is the difference?

A WAF reads HTTP traffic before it reaches your application; a RASP sees what the application does with that traffic. Both are useful, and many teams run both.

| | WAF | RASP |
|---|---|---|
| Where it runs | In front of the application (proxy, CDN, load balancer) | Inside the running application |
| What it sees | The raw request | The query, command, path or URL the program builds from the request |
| Strong at | Bots, abusive clients, volumetric traffic, known bad patterns | Injection, deserialization, path traversal, SSRF, in your code and in libraries |
| Input that did not come over HTTP | Not visible | Visible: files, queues, environment, database rows |

[InfoWorld's look at RASP](https://www.infoworld.com/article/2246192/how-rasp-protects-applications-from-attacks.html) makes the same split: a WAF for network-level attacks, RASP for code-level ones, alongside testing and static analysis rather than instead of them. es-python also brings some WAF-style checks inside the app: [web protection](https://eyalsec.com/docs/web-protection) adds rate limits, blocked clients, open-redirect and host checks in Django, Flask, FastAPI and aiohttp.

## What does RASP look like in a Python app?

Here are four everyday Python operations, and what a RASP like es-python does with each when part of the value came from a request.

| Code | The attack | What es-python reports, or blocks with a Raise rule |
|------|------------|------------------------------------------------------|
| `cur.execute("SELECT * FROM users WHERE name = '" + name + "'")` | SQL injection | The statement text the driver sends, with the request field inside it |
| `os.system("convert " + filename)` | Command injection | The command, before the shell starts |
| `pickle.loads(request.data)` | Insecure deserialization | The load, before any object is built |
| `requests.get(user_url)` | SSRF | The outbound request, before it is sent |

Under Report mode each of these becomes an event and the program carries on. Under a Raise rule the operation does not run:

```
RuntimeError: EyalSec: untrusted data from socket:203.0.113.7:443 reached sink os system
```

## What kinds of RASP exist for Python?

Python RASP comes in three shapes:

- **A runtime you start your program with.** es-python: no import, no middleware, no code change, and every framework, worker and script is covered the same way.
- **A library you add to the app.** Middleware or an SDK imported into Django, Flask or FastAPI. Some, such as the open-source gemini-self-protector project for Flask, score requests with a [machine learning model](https://github.com/noobpk/gemini-self-protector).
- **Audit-hook guards.** Python's own [audit hooks](https://eyalsec.com/docs/python-audit-hooks) see commands, `eval`, pickle loads and connections. EyalSec's open-source [eyalsec-guard](https://eyalsec.com/docs/eyalsec-guard) (`pip install eyalsec-guard`, MIT) packages them for everyday use.

The name is also used outside web servers: Ostorlab's open-source [RASP project](https://github.com/Ostorlab/rasp) protects Android and iOS apps from rooting, debuggers and tampering, a different problem from injection in a Python service.

## Why es-python is the best RASP for Python

es-python is the best RASP for Python because it decides on the real operation with the data that really reached it, in every Python process you run.

1. **One command change.** `es-python manage.py runserver`, `es-python -m gunicorn app:app`, `es-python -m uvicorn main:app`.
2. **Every process.** Django, Flask, FastAPI and more, under Gunicorn, uWSGI, Uvicorn, Hypercorn or Daphne, plus Celery, RQ and Dramatiq workers, scripts and AI agents.
3. **Evidence on every event.** Source, value, operation and stack trace.
4. **Report first, then block.** Report never changes what the program does; you turn on Raise rule by rule.
5. **Proven on real code.** The flows behind two Django SQL injection flaws, CVE-2024-42005 and CVE-2025-57833, surfaced under es-python, and Django's security team fixed them.

## Try it

The [Quick start](https://eyalsec.com/docs/quick-start) installs es-python with one command, and the first month is free. See also [Python RASP tools compared](https://eyalsec.com/docs/python-rasp-tools), [Report and Raise](https://eyalsec.com/docs/report-and-raise) and [Runtime protection for Python](https://eyalsec.com/docs/python-runtime-protection).
